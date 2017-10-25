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

I think the best way to understand an interactive program is to break it down by user behaviors. In the following section, I will explain the code that serves each individual bahavior.

## User Behaviours

+ User installs the extension
+ User searches a keyword
    + the moment he hits "click"
    + the moment the page is done loading
+ User clicks a link on the result page
+ User turns turns the off-switch
    + the whole program
    + re-ranking feature
+ User requests visualization

### 1. User installs the program

The first time user installs the program, function `generateUUID()` will be triggered. This function generates a unique user ID, sends it to the servlet (who will store this id into database) and stores it locally in user's machine.

### 2. User searches a keyword

#### 2.1 the moment he hits "click"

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

This part gets the query word and sends it to background page to handle. Then, starting from line 173 in `scripts/background.js`, that function handles the keyword. 


```
    if (simulateTab && simulateTab.id === sender.tab.id) {
        return callback({ simulate: true });
    } else {
        callback({ simulate: false });
    }
```
This is used to distinguish between user's search page and simulated search page. A series of different actions will be carried out on those pages, so it's quite important to distinguish. 

```
requestHandlers.handle_search = function(data, callback, sender) {
    var q = data.q;
    if (simulateTab && simulateTab.id === sender.tab.id) {
        return callback({ simulate: true });
    } else {
        callback({ simulate: false });
    }
    if (lastSearch != q) {
        lastSearch = q;
        if (popupSettings.started) {
            $.ajax({
                type: 'POST',
                url: encodeURI(apihost + '/QueryGenerator/QueryGenerator?action=Q&query=' + q + '&uid=' + popupSettings.uuid + '&numcover=4'),
                success: function(keywords) {
                    last_generated_topics = [];
                    $.each(keywords, function(key, val) {
                        console.log(key + ", " + val);
                        if (key == "input") {
                            last_user_topic = val;
                            addTopic(userTopics, val);
                            addQuery(userQueries, q.replace(/[^A-Za-z0-9]/g, ' '));
                        } else {
                            keywordsPools = keywordsPools.concat(key);
                            last_generated_topics.push(val);
                            addTopic(generatedTopics, val);
                            addQuery(generatedQueries, key);
                        }
                        saveTopics();
                        saveLastTopics();
                        saveQueries();
                    });
                }
            });
        }
    }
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

This function calls `simulateSearch()` every 5 seconds. If keyword pool is not empty, `simulateSearch()` takes care of simulating. Keep in mind that normally a simalating tab will be closed as soon as the randomly clicked page is rendered. But in case that some page takes forever to load and hence blocks the process, I set a timeout of 10 seconds.

One problem I came across is that, some randomly clicked link is actually a url for a file, say, a PDF file. If the program clicks on it, the browser starts downloading the PDF file, which is not what we want. Also, a PDF file does not necessarily has url that ends with ".pdf". To address this issue, in the `scripts/content.js`:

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
    }
```
We use ajax to check the file type behind that certain url. Then the bgp returns the answer to the content script concerning whether that link is clickable. You might wonder why go through the bgp? Seems much trouble huh? Well, that is because content script cannot fire http request. It is called cross-origin requests, which are prohibited.

#### 2.2 the moment the page is done loading

When the result page is done loading, our program scans the page and sends snippets attached to the links to the servlet. In return, the program receives a array of integer that represents the way we are going to re-rank the items on this page. 

### 3. User clicks a link on the result page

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

### 4. User turns on/off certain feature or the whole program

This part is also quite easy. For now you only have to worry about the off switch of the whole program. The statue of the program is stored with `store.js`. And the button in the popup window changes the state. Read `popup.html` and `scripts/popup.js`.

### 5. User requests visualization

This is really kind of difficult to explain. The difficult part I guess is how to organize the hierarchical topics. Each cover query has a topic, which is something like "xxa/xxb/xxc". What happens in `viz/firstchart.js` is basically parsing this hierarchical data. It's rare you might touch this part, so my recommendation is to leave this part alone.

# A few more things

+ All data is stored with `store.js`. User-id, program settings and user history. Because we do not provide cloud service, all this information is local.
+ Some permissions in `manifest.json` are obsolete. I will delete extra ones, so do not get confused.
+ What's difficult about this program is how content scripts and bgp work together.
+ I'll update re-ranking feature soon.
+ Feel free to contact me.