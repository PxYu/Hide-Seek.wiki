# Prerequisites

Before reading this documentation, make sure you have prior knowledge in Chrome extension development and JavaScript. Specifically, you need to understand:

+ basic elements of Chrome extension including
    + manifest file
    + background page
    + content script
    + communication between background page and content script
+ basic knowledge of JavaScript including
    + JQuery
    + ajax
    + grammar of Javascript
    + callback mechanism of JS

For more information on Chrome extension development, I highly recommend [this](https://developer.chrome.com/extensions). There are tons of tutorials on JS, like [this one](https://www.w3schools.com/js/).

# Understanding by Behaviours

I think the best way to understand an interative program is to break it down by user behaviours. In the following section, I will explain the code that serves each individual bahaviour.

## User Behaviours

+ User searchs a keyword
+ User clicks a link on the result page
+ User turns on/off certain feature or the whole program
+ User requests visualization

### 1. User searchs a keyword

Now, given that the extension is turned on, the program should get user's search query, send it along with necessary information to the server, catch returned cover queries, open a new tab for each cover query and randomly click a link on the simulated page. Let's see how it's done with JS code.

In `manifest.json` file:
```
    "content_scripts": [{
        "all_frames": false,
        "css": [
            "styles/fonts.css"
        ],
        "js": [
            "bower_components/jquery/dist/jquery.js",
            "scripts/content.js"
        ],
        "matches": [
            "http://www.google.com.hk/*",
            "https://www.google.com.hk/*",
            "http://www.google.com/*",
            "https://www.google.com/*"
        ]
    }]
```

This means that content.js will be injected into the web page everytime there is a google search. Then, in `scripts/content.js`:

```
    if (href.indexOf('www.google.com.hk/search') != -1 || href.indexOf('www.google.com/search') != -1) {
        var q = decodeURIComponent(getQueryString(href, 'q'));
        console.log('q', q);
        if (q) {
            chrome.extension.sendRequest({ handler: 'handle_search', q: q }, function(result) {
                console.log('result', result);
```

This part gets the query word and sends it to background page to handle. Then, starting from line 250 in `scripts/background.js`, that function handles the keyword. 


```
    if (simulateTab && simulateTab.id === sender.tab.id) {
        return callback({ simulate: true });
    } else {
        callback({ simulate: false });
    }
```
This is used to distinguish between user's search page and simulated search page. A series of different actions will be carried out on those pages, so it's quite important to distinguish. 

```
        if (popupSettings.started) {
            $.ajax({
                type: 'GET',
                url: apihost + '/QueryGenerator/QueryGenerator?query=' + q + '&id=' + popupSettings.uuid + '&numcover=4',
                success: function(keywords) {
                    if (keywords && keywords.length) {
                        var jsons = JSON.parse(keywords);
                        // console.log(jsons);
                        last_generated_topics = [];
                        $.each(jsons, function(key, value) {
                            if (key == "input") {
                                last_user_topic = value;
                                addTopic(userTopics, value);
                                addQuery(userQueries, q.replace(/[^A-Za-z0-9]/g, ' '));
                            } else if (key == "notopic") {
                                keywordsPools = keywordsPools.concat(value);
                                addQuery(generatedQueries, value);
                            } else if (key != "db") {
                                keywordsPools = keywordsPools.concat(key);
                                last_generated_topics.push(value);
                                addTopic(generatedTopics, value);
                                addQuery(generatedQueries, key);
                            }
                        })
                        saveTopics();
                        saveLastTopics();
                        saveQueries();
                    }
                }
            });
        }
```

This part sends the query, user id and number of cover queries to generated to the remote servlet. You do not have to worry about how this servlet handles your request. The rest of this part serves to save data into storage (store.js imported in `background.html`) and keyword pool. 

```
// check if user makes a google search every 5 seconds
setInterval(function() {
    if (!popupSettings.started) {
        return;
    }
    simulateSearch();
}, 5 * 1000);
```

This function calls `simulateSearch()` every 5 seconds. If keyword pool is not empty, `simulateSearch()` takes care of simulating. Keep in mind that normally a simalating tab will be closed as soon as the randomly clicked page is rendered. But in case that some page takes forever to load and hence block the process, I set a timeout of 10 seconds.

One problem I came across is that, some randomly clicked link is actually a url for a file, say, a PDF file. If the program clicks on it, the browser starts downloading the PDF file, which is not what we want. Also, a PDF file does not necessarily exists with urls that end with ".pdf". To address this issue, in the `scripts/content.js`:

```
// make sure random click does not trigger a download
                    chrome.runtime.sendMessage({
                        method: 'HEAD',
                        action: 'A',
                        url: alist[idx].href,
                        rank: idx
                    }, function(response) {
                        console.log(response.status);
                        if (response.status == "YES") {
                            alist[idx].click();
                        } else {}
                    });
```
I capture the link to be clicked and send it to the background page. Then in the bgp (short for background page):

```
// check url content type: for simulation random click
chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {
    if (request.action == 'A') {
        $.ajax({
            type: request.method,
            url: request.url,
            async: true
        }).done(function(message, text, jqXHR) {
            var type = jqXHR.getResponseHeader('Content-Type').split(";")[0];
            if (type == "text/html") {
                sendResponse({ status: "YES" });
                rank = request.rank + 1;
            } else {
                console.log("%%%%%%%% Cannot open type: " + type + " %%%%%%%%");
                sendResponse({ status: "NO" });
            }
        })
    } else if (request.action == 'R') {
        sendResponse({ status: popupSettings.rerank })
    }
    return true;
})
```
We use ajax to check the file type behind that certain url. Then the bgp returns the answer to the content script concerning whether that link is clickable. You might wonder why go through the bgp? Seems much trouble huh? Well, that is because content script cannot fire http request. It is called cross-origin requests, which are prohibited.

### 2. User clicks a link on the result page

When a user clicks a link, the extension sends what he/she clicks to the server.

In `scripts/content.js`:

```
                    // sent click info
                    $('#res .g .r a').click(function() {
                        var self = $(this);
                        var url = self.attr('href');
                        if (url.indexOf('/url?') == 0) {
                            url = decodeURIComponent(getQueryString(url, 'url'));
                        }
                        var i = 0;
                        $.each(hrefArray, function(index, value) {
                            if (hrefArray[index] == url) {
                                i = index;
                            }
                        })
                        var title = self.text();
                        var keyword = $('#lst-ib').val();

                        chrome.extension.sendRequest({
                            handler: 'query_generator',
                            url: url,
                            title: title,
                            keyword: keyword,
                            index: i
                        });
                    });
```

This request is handled by "query_generator" in the bgp. And see line 86 in `scripts/background.js`. It's quite self-explanatory.

### 3. User turns on/off certain feature or the whole program

This part is also quite easy. For now you only have to worry about the off switch of the whole program. The statue of the program is stored with `store.js`. And the button in the popup window changes the state. Read `popup.html` and `scripts/popup.js`.

### 4. User requests visualization

This is really kind of difficult to explain. The difficult part I guess is how to organize the hierarchical topics. Each cover query has a topic, which is something like "xxa/xxb/xxc". What happens in `viz/firstchart.js` is basically parsing this hierarchical data. It's rare you might touch this part, so my recommendation is to leave this part alone.

# A few more things

+ All data is stored with `store.js`. User-id, program settings and user history. Because we do not provide cloud service, all this information is local.
+ Some permissions in `manifest.json` are obsolete. I will delete extra ones, so do not get confused.
+ What's difficult about this program is how content scripts and bgp work together.
+ I'll update re-ranking feature soon.
+ Feel free to contact me.