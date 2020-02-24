轉載，From http://blog.haoji.me/chrome-plugin-develop.html


# 寫在前面

我花了將近一個多月的時間斷斷續續寫下這篇博文，並精心寫下完整demo，所以轉載務必保留 http://blog.haoji.me/chrome-plugin-develop.html 。本文所有涉及到的大部分代碼均在這個demo裡面：https://github.com/sxei/chrome-plugin-demo ，大家可以直接下載下來運行。

另外，本文圖片較多，請耐心等待加載完畢。

本文目錄：

![](http://image.liuxianan.com/201707/20170710_222547_735_9922.png)

demo部分截圖：

![](http://image.liuxianan.com/201707/20170710_223150_516_6129.png)

鑑於有很多網友有交流學習Chrome插件的訴求，所以最近建了一個QQ群，僅僅是為了提供一個互相交流學習的平台：

![](https://img2018.cnblogs.com/blog/352797/201912/352797-20191224150253756-1072265903.png)

## 倉庫說明

* `full-chrome-plugin-demo`：大部分demo代碼都在這個倉庫；
* `simple-chrome-plugin-demo`：最精簡的Chrome倉庫模板，當需要快速寫一個簡單倉庫時可以基於這個模板；
* `page-action-demo`：關於`page-action`部分的demo代碼，由於這部分代碼和`full-chrome-plugin-demo`衝突，所以單獨拿出來；

# 前言

## 什麼是Chrome插件

嚴格來講，我們正在說的東西應該叫Chrome擴展(`Chrome Extension`)，真正意義上的Chrome插件是更底層的瀏覽器功能擴展，可能需要對瀏覽器源碼有一定掌握才有能力去開發。鑑於Chrome插件的叫法已經習慣，本文也全部採用這種叫法，但讀者需深知本文所描述的Chrome插件實際上指的是Chrome擴展。

Chrome插件是一個用Web技術開發、用來增強瀏覽器功能的軟件，它其實就是一個由HTML、CSS、JS、圖片等資源組成的一個[.crx](https://developer.chrome.com/extensions/crx)後綴的壓縮包.

個人猜測`crx`可能是`Chrome Extension`如下3個字母的簡寫：

![](http://image.liuxianan.com/201706/20170619_114836_364_3616.png)

另外，其實不只是前端技術，Chrome插件還可以配合C++編寫的dll動態鏈接庫實現一些更底層的功能(NPAPI)，比如全屏幕截圖。

![360搶票王插件dll截圖](http://image.liuxianan.com/201706/20170626_112802_406_9027.png)

> 由於安全原因，Chrome瀏覽器42以上版本已經陸續不再支持NPAPI插件，取而代之的是更安全的PPAPI。

## 學習Chrome插件開發有什麼意義

增強瀏覽器功能，輕鬆實現屬於自己的“定製版”瀏覽器，等等。

Chrome插件提供了很多實用API供我們使用，包括但不限於：

* 書籤控制；
* 下載控制；
* 窗口控制；
* 標籤控制；
* 網絡請求控制，各類事件監聽；
* 自定義原生菜單；
* 完善的通信機制；
* 等等；

## 為什麼是Chrome插件而不是Firefox插件

1. Chrome佔有率更高，更多人用；
2. 開發更簡單；
3. 應用場景更廣泛，Firefox插件只能運行在Firefox上，而Chrome除了Chrome瀏覽器之外，還可以運行在所有webkit內核的國產瀏覽器，比如360極速瀏覽器、360安全瀏覽器、搜狗瀏覽器、QQ瀏覽器等等；
4. 除此之外，Firefox瀏覽器也對Chrome插件的運行提供了一定的支持；

# 開發與調試

Chrome插件沒有嚴格的項目結構要求，只要保證本目錄有一個`manifest.json`即可，也不需要專門的IDE，普通的web開發工具即可。

從右上角菜單->更多工具->擴展程序可以進入 插件管理頁面，也可以直接在地址欄輸入 [chrome://extensions](chrome://extensions/) 訪問。

![](http://image.liuxianan.com/201706/20170620_195047_992_5668.png)

勾選`開發者模式`即可以文件夾的形式直接加載插件，否則只能安裝`.crx`格式的文件。Chrome要求插件必須從它的Chrome應用商店安裝，其它任何網站下載的都無法直接安裝，所以，其實我們可以把`crx`文件解壓，然後通過開發者模式直接加載。

開發中，代碼有任何改動都必須重新加載插件，只需要在插件管理頁按下`Ctrl+R`即可，以防萬一最好還把頁面刷新一下。

# 核心介紹

## manifest.json

這是一個Chrome插件最重要也是必不可少的文件，用來配置所有和插件相關的配置，必須放在根目錄。其中，`manifest_version`、`name`、`version`3個是必不可少的，`description`和`icons`是推薦的。

下面給出的是一些常見的配置項，均有中文註釋，完整的配置文檔請戳[這裡](https://developer.chrome.com/extensions/manifest)。

```javascript
{
	// 清單文件的版本，這個必須寫，而且必須是2
	"manifest_version": 2,
	// 插件的名稱
	"name": "demo",
	// 插件的版本
	"version": "1.0.0",
	// 插件描述
	"description": "簡單的Chrome擴展demo",
	// 圖標，一般偷懶全部用一個尺寸的也沒問題
	"icons":
	{
		"16": "img/icon.png",
		"48": "img/icon.png",
		"128": "img/icon.png"
	},
	// 會一直常駐的後台JS或後台頁面
	"background":
	{
		// 2種指定方式，如果指定JS，那麼會自動生成一個背景頁
		"page": "background.html"
		//"scripts": ["js/background.js"]
	},
	// 瀏覽器右上角圖標設置，browser_action、page_action、app必須三選一
	"browser_action": 
	{
		"default_icon": "img/icon.png",
		// 圖標懸停時的標題，可選
		"default_title": "這是一個示例Chrome插件",
		"default_popup": "popup.html"
	},
	// 當某些特定頁面打開才顯示的圖標
	/*"page_action":
	{
		"default_icon": "img/icon.png",
		"default_title": "我是pageAction",
		"default_popup": "popup.html"
	},*/
	// 需要直接注入頁面的JS
	"content_scripts": 
	[
		{
			//"matches": ["http://*/*", "https://*/*"],
			// "<all_urls>" 表示匹配所有地址
			"matches": ["<all_urls>"],
			// 多個JS按順序注入
			"js": ["js/jquery-1.8.3.js", "js/content-script.js"],
			// JS的注入可以隨便一點，但是CSS的注意就要千萬小心了，因為一不小心就可能影響全局樣式
			"css": ["css/custom.css"],
			// 代碼注入的時間，可選值： "document_start", "document_end", or "document_idle"，最後一個表示頁面空閒時，默認document_idle
			"run_at": "document_start"
		},
		// 這裡僅僅是為了演示content-script可以配置多個規則
		{
			"matches": ["*://*/*.png", "*://*/*.jpg", "*://*/*.gif", "*://*/*.bmp"],
			"js": ["js/show-image-content-size.js"]
		}
	],
	// 權限申請
	"permissions":
	[
		"contextMenus", // 右鍵菜單
		"tabs", // 標籤
		"notifications", // 通知
		"webRequest", // web請求
		"webRequestBlocking",
		"storage", // 插件本地存儲
		"http://*/*", // 可以通過executeScript或者insertCSS訪問的網站
		"https://*/*" // 可以通過executeScript或者insertCSS訪問的網站
	],
	// 普通頁面能夠直接訪問的插件資源列表，如果不設置是無法直接訪問的
	"web_accessible_resources": ["js/inject.js"],
	// 插件主頁，這個很重要，不要浪費了這個免費廣告位
	"homepage_url": "https://www.baidu.com",
	// 覆蓋瀏覽器默認頁面
	"chrome_url_overrides":
	{
		// 覆蓋瀏覽器默認的新標籤頁
		"newtab": "newtab.html"
	},
	// Chrome40以前的插件配置頁寫法
	"options_page": "options.html",
	// Chrome40以後的插件配置頁寫法，如果2個都寫，新版Chrome只認後面這一個
	"options_ui":
	{
		"page": "options.html",
		// 添加一些默認的樣式，推薦使用
		"chrome_style": true
	},
	// 向地址欄註冊一個關鍵字以提供搜索建議，只能設置一個關鍵字
	"omnibox": { "keyword" : "go" },
	// 默認語言
	"default_locale": "zh_CN",
	// devtools頁面入口，注意只能指向一個HTML文件，不能是JS文件
	"devtools_page": "devtools.html"
}
```

## content-scripts

所謂[content-scripts](https://developer.chrome.com/extensions/content_scripts)，其實就是Chrome插件中向頁面注入腳本的一種形式（雖然名為script，其實還可以包括css的），借助`content-scripts`我們可以實現通過配置的方式輕鬆向指定頁面注入JS和CSS（如果需要動態注入，可以參考下文），最常見的比如：廣告屏蔽、頁面CSS定製，等等。

示例配置：

```javascript
{
	// 需要直接注入頁面的JS
	"content_scripts": 
	[
		{
			//"matches": ["http://*/*", "https://*/*"],
			// "<all_urls>" 表示匹配所有地址
			"matches": ["<all_urls>"],
			// 多個JS按順序注入
			"js": ["js/jquery-1.8.3.js", "js/content-script.js"],
			// JS的注入可以隨便一點，但是CSS的注意就要千萬小心了，因為一不小心就可能影響全局樣式
			"css": ["css/custom.css"],
			// 代碼注入的時間，可選值： "document_start", "document_end", or "document_idle"，最後一個表示頁面空閒時，默認document_idle
			"run_at": "document_start"
		}
	],
}
```

特別注意，如果沒有主動指定`run_at`為`document_start`（默認為`document_idle`），下面這種代碼是不會生效的：

```javascript
document.addEventListener('DOMContentLoaded', function()
{
	console.log('我被執行了！');
});
```

`content-scripts`和原始頁面共享DOM，但是不共享JS，如要訪問頁面JS（例如某個JS變量），只能通過`injected js`來實現。`content-scripts`不能訪問絕大部分`chrome.xxx.api`，除了下面這4種：

* chrome.extension(getURL , inIncognitoContext , lastError , onRequest , sendRequest)
* chrome.i18n
* chrome.runtime(connect , getManifest , getURL , id , onConnect , onMessage , sendMessage)
* chrome.storage

其實看到這裡不要悲觀，這些API絕大部分時候都夠用了，非要調用其它API的話，你還可以通過通信來實現讓background來幫你調用（關於通信，後文有詳細介紹）。

好了，Chrome插件給我們提供了這麼強大的JS注入功能，剩下的就是發揮你的想像力去玩弄瀏覽器了。

## background

後台（姑且這麼翻譯吧），是一個常駐的頁面，它的生命週期是插件中所有類型頁面中最長的，它隨著瀏覽器的打開而打開，隨著瀏覽器的關閉而關閉，所以通常把需要一直運行的、啟動就運行的、全局的代碼放在background裡面。

background的權限非常高，幾乎可以調用所有的Chrome擴展API（除了devtools），而且它可以無限制跨域，也就是可以跨域訪問任何網站而無需要求對方設置`CORS`。

> 經過測試，其實不止是background，所有的直接通過`chrome-extension://id/xx.html`這種方式打開的網頁都可以無限制跨域。

配置中，`background`可以通過`page`指定一張網頁，也可以通過`scripts`直接指定一個JS，Chrome會自動為這個JS生成一個默認的網頁：

```javascript
{
	// 會一直常駐的後台JS或後台頁面
	"background":
	{
		// 2種指定方式，如果指定JS，那麼會自動生成一個背景頁
		"page": "background.html"
		//"scripts": ["js/background.js"]
	},
}
```

需要特別說明的是，雖然你可以通過`chrome-extension://xxx/background.html`直接打開後台頁，但是你打開的後台頁和真正一直在後台運行的那個頁面不是同一個，換句話說，你可以打開無數個`background.html`，但是真正在後台常駐的只有一個，而且這個你永遠看不到它的界面，只能調試它的代碼。

## event-pages

這裡順帶介紹一下[event-pages](https://developer.chrome.com/extensions/event_pages)，它是一個什麼東西呢？鑑於background生命週期太長，長時間掛載後台可能會影響性能，所以Google又弄一個`event-pages`，在配置文件上，它與background的唯一區別就是多了一個`persistent`參數：

```javascript
{
	"background":
	{
		"scripts": ["event-page.js"],
		"persistent": false
	},
}
```

它的生命週期是：在被需要時加載，在空閒時被關閉，什麼叫被需要時呢？比如第一次安裝、插件更新、有content-script向它發送消息，等等。

除了配置文件的變化，代碼上也有一些細微變化，個人這個簡單瞭解一下就行了，一般情況下background也不會很消耗性能的。

## popup

`popup`是點擊`browser_action`或者`page_action`圖標時打開的一個小窗口網頁，焦點離開網頁就立即關閉，一般用來做一些臨時性的交互。

![博客園網摘插件popup效果](http://image.liuxianan.com/201706/20170619_161102_335_9254.png)

`popup`可以包含任意你想要的HTML內容，並且會自適應大小。可以通過`default_popup`字段來指定popup頁面，也可以調用`setPopup()`方法。

配置方式：

```javascript
{
	"browser_action":
	{
		"default_icon": "img/icon.png",
		// 圖標懸停時的標題，可選
		"default_title": "這是一個示例Chrome插件",
		"default_popup": "popup.html"
	}
}
```

![](http://image.liuxianan.com/201705/20170531_172243_007_2793.png)

需要特別注意的是，由於單擊圖標打開popup，焦點離開又立即關閉，所以popup頁面的生命週期一般很短，需要長時間運行的代碼千萬不要寫在popup裡面。

在權限上，它和background非常類似，它們之間最大的不同是生命週期的不同，popup中可以直接通過`chrome.extension.getBackgroundPage()`獲取background的window對象。

## injected-script

這裡的`injected-script`是我給它取的，指的是通過DOM操作的方式向頁面注入的一種JS。為什麼要把這種JS單獨拿出來討論呢？又或者說為什麼需要通過這種方式注入JS呢？

這是因為`content-script`有一個很大的“缺陷”，也就是無法訪問頁面中的JS，雖然它可以操作DOM，但是DOM卻不能調用它，也就是無法在DOM中通過綁定事件的方式調用`content-script`中的代碼（包括直接寫`onclick`和`addEventListener`2種方式都不行），但是，“在頁面上添加一個按鈕並調用插件的擴展API”是一個很常見的需求，那該怎麼辦呢？其實這就是本小節要講的。

在`content-script`中通過DOM方式向頁面注入`inject-script`代碼示例：

```javascript
// 向頁面注入JS
function injectCustomJs(jsPath)
{
	jsPath = jsPath || 'js/inject.js';
	var temp = document.createElement('script');
	temp.setAttribute('type', 'text/javascript');
	// 獲得的地址類似：chrome-extension://ihcokhadfjfchaeagdoclpnjdiokfakg/js/inject.js
	temp.src = chrome.extension.getURL(jsPath);
	temp.onload = function()
	{
		// 放在頁面不好看，執行完後移除掉
		this.parentNode.removeChild(this);
	};
	document.head.appendChild(temp);
}
```

你以為這樣就行了？執行一下你會看到如下報錯：

	Denying load of chrome-extension://efbllncjkjiijkppagepehoekjojdclc/js/inject.js. Resources must be listed in the web_accessible_resources manifest key in order to be loaded by pages outside the extension.

意思就是你想要在web中直接訪問插件中的資源的話必須顯示聲明才行，配置文件中增加如下：

```javascript
{
	// 普通頁面能夠直接訪問的插件資源列表，如果不設置是無法直接訪問的
	"web_accessible_resources": ["js/inject.js"],
}
```

至於`inject-script`如何調用`content-script`中的代碼，後面我會在專門的一個消息通信章節詳細介紹。

## homepage_url

開發者或者插件主頁設置，一般會在如下2個地方顯示：

![](http://image.liuxianan.com/201705/20170531_105821_586_0442.png)

![](http://image.liuxianan.com/201705/20170531_105907_256_9087.png)

# Chrome插件的8種展示形式

## browserAction(瀏覽器右上角)

通過配置`browser_action`可以在瀏覽器的右上角增加一個圖標，一個`browser_action`可以擁有一個圖標，一個`tooltip`，一個`badge`和一個`popup`。

示例配置如下：

```json
"browser_action":
{
	"default_icon": "img/icon.png",
	"default_title": "這是一個示例Chrome插件",
	"default_popup": "popup.html"
}
```

### 圖標

`browser_action`圖標推薦使用寬高都為19像素的圖片，更大的圖標會被縮小，格式隨意，一般推薦png，可以通過manifest中`default_icon`字段配置，也可以調用setIcon()方法。

### tooltip

修改`browser_action`的manifest中`default_title`字段，或者調用`setTitle()`方法。

![](http://image.liuxianan.com/201705/20170531_170829_477_1329.png)

### badge

所謂`badge`就是在圖標上顯示一些文本，可以用來更新一些小的擴展狀態提示信息。因為badge空間有限，所以只支持4個以下的字符（英文4個，中文2個）。badge無法通過配置文件來指定，必須通過代碼實現，設置badge文字和顏色可以分別使用`setBadgeText()`和`setBadgeBackgroundColor()`。

```javascript
chrome.browserAction.setBadgeText({text: 'new'});
chrome.browserAction.setBadgeBackgroundColor({color: [255, 0, 0, 255]});
```

效果：

![](http://image.liuxianan.com/201705/20170531_171447_912_1165.png)

## pageAction(地址欄右側)

所謂`pageAction`，指的是只有當某些特定頁面打開才顯示的圖標，它和`browserAction`最大的區別是一個始終都顯示，一個只在特定情況才顯示。

需要特別說明的是早些版本的Chrome是將pageAction放在地址欄的最右邊，左鍵單擊彈出popup，右鍵單擊則彈出相關默認的選項菜單：

![](http://image.liuxianan.com/201705/20170531_103311_849_4399.png)

而新版的Chrome更改了這一策略，pageAction和普通的browserAction一樣也是放在瀏覽器右上角，只不過沒有點亮時是灰色的，點亮了才是彩色的，灰色時無論左鍵還是右鍵單擊都是彈出選項：

![](http://image.liuxianan.com/201705/20170531_104038_208_9352.gif)

> 具體是從哪一版本開始改的沒去仔細考究，反正知道v50.0的時候還是前者，v58.0的時候已改為後者。

調整之後的`pageAction`我們可以簡單地把它看成是可以置灰的`browserAction`。

* chrome.pageAction.show(tabId) 顯示圖標；
* chrome.pageAction.hide(tabId) 隱藏圖標；

示例(只有打開百度才顯示圖標)：

```javascript
// manifest.json
{
	"page_action":
	{
		"default_icon": "img/icon.png",
		"default_title": "我是pageAction",
		"default_popup": "popup.html"
	},
	"permissions": ["declarativeContent"]
}

// background.js
chrome.runtime.onInstalled.addListener(function(){
	chrome.declarativeContent.onPageChanged.removeRules(undefined, function(){
		chrome.declarativeContent.onPageChanged.addRules([
			{
				conditions: [
					// 只有打開百度才顯示pageAction
					new chrome.declarativeContent.PageStateMatcher({pageUrl: {urlContains: 'baidu.com'}})
				],
				actions: [new chrome.declarativeContent.ShowPageAction()]
			}
		]);
	});
});
```

效果圖：

![](http://image.liuxianan.com/201705/20170531_174018_541_0451.gif)

## 右鍵菜單

通過開發Chrome插件可以自定義瀏覽器的右鍵菜單，主要是通過`chrome.contextMenus`API實現，右鍵菜單可以出現在不同的上下文，比如普通頁面、選中的文字、圖片、鏈接，等等，如果有同一個插件裡面定義了多個菜單，Chrome會自動組合放到以插件名字命名的二級菜單裡，如下：

![](http://image.liuxianan.com/201705/20170531_151134_967_0243.png)

### 最簡單的右鍵菜單示例

```javascript
// manifest.json
{"permissions": ["contextMenus"]}

// background.js
chrome.contextMenus.create({
	title: "測試右鍵菜單",
	onclick: function(){alert('您點擊了右鍵菜單！');}
});
```

效果：

![](http://image.liuxianan.com/201705/20170531_145957_183_0527.png)

### 添加右鍵百度搜索

```javascript
// manifest.json
{"permissions": ["contextMenus"， "tabs"]}

// background.js
chrome.contextMenus.create({
	title: '使用度娘搜索：%s', // %s表示選中的文字
	contexts: ['selection'], // 只有當選中文字時才會出現此右鍵菜單
	onclick: function(params)
	{
		// 注意不能使用location.href，因為location是屬於background的window對象
		chrome.tabs.create({url: 'https://www.baidu.com/s?ie=utf-8&wd=' + encodeURI(params.selectionText)});
	}
});
```

效果如下：

![](http://image.liuxianan.com/201705/20170531_160358_202_7248.png)

### 語法說明

這裡只是簡單列舉一些常用的，完整API參見：https://developer.chrome.com/extensions/contextMenus

```javascript
chrome.contextMenus.create({
	type: 'normal'， // 類型，可選：["normal", "checkbox", "radio", "separator"]，默認 normal
	title: '菜單的名字', // 顯示的文字，除非為“separator”類型否則此參數必需，如果類型為“selection”，可以使用%s顯示選定的文本
	contexts: ['page'], // 上下文環境，可選：["all", "page", "frame", "selection", "link", "editable", "image", "video", "audio"]，默認page
	onclick: function(){}, // 單擊時觸發的方法
	parentId: 1, // 右鍵菜單項的父菜單項ID。指定父菜單項將會使此菜單項成為父菜單項的子菜單
	documentUrlPatterns: 'https://*.baidu.com/*' // 只在某些頁面顯示此右鍵菜單
});
// 刪除某一個菜單項
chrome.contextMenus.remove(menuItemId)；
// 刪除所有自定義右鍵菜單
chrome.contextMenus.removeAll();
// 更新某一個菜單項
chrome.contextMenus.update(menuItemId, updateProperties);
```

## override(覆蓋特定頁面)

使用`override`頁可以將Chrome默認的一些特定頁面替換掉，改為使用擴展提供的頁面。

擴展可以替代如下頁面：

* 歷史記錄：從工具菜單上點擊歷史記錄時訪問的頁面，或者從地址欄直接輸入 [chrome://history](chrome://history)
* 新標籤頁：當創建新標籤的時候訪問的頁面，或者從地址欄直接輸入 [chrome://newtab](chrome://newtab)
* 書籤：瀏覽器的書籤，或者直接輸入 [chrome://bookmarks](chrome://bookmarks)

注意：

* 一個擴展只能替代一個頁面；
* 不能替代隱身窗口的新標籤頁；
* 網頁必須設置title，否則用戶可能會看到網頁的URL，造成困擾；

下面的截圖是默認的新標籤頁和被擴展替換掉的新標籤頁。

![](http://image.liuxianan.com/201705/20170531_180326_487_3396.png)

代碼（注意，一個插件只能替代一個默認頁，以下僅為演示）：

```javascript
"chrome_url_overrides":
{
	"newtab": "newtab.html",
	"history": "history.html",
	"bookmarks": "bookmarks.html"
}
```

## devtools(開發者工具)

### 預熱

使用過vue的應該見過這種類型的插件：

![](http://image.liuxianan.com/201706/20170605_181456_375_7033.png)

是的，Chrome允許插件在開發者工具(devtools)上動手腳，主要表現在：

* 自定義一個和多個和`Elements`、`Console`、`Sources`等同級別的面板；
* 自定義側邊欄(sidebar)，目前只能自定義`Elements`面板的側邊欄；

先來看2張簡單的demo截圖，自定義面板（判斷當前頁面是否使用了jQuery）：

![](http://image.liuxianan.com/201706/20170613_220126_669_2411.png)

自定義側邊欄（獲取當前頁面所有圖片）：

![](http://image.liuxianan.com/201706/20170605_175952_228_8829.png)

### devtools擴展介紹

主頁：https://developer.chrome.com/extensions/devtools

來一張官方圖片：

![](http://image.liuxianan.com/201706/20170606_170623_349_6923.png)

每打開一個開發者工具窗口，都會創建devtools頁面的實例，F12窗口關閉，頁面也隨著關閉，所以devtools頁面的生命週期和devtools窗口是一致的。devtools頁面可以訪問一組特有的`DevTools API`以及有限的擴展API，這組特有的`DevTools API`只有devtools頁面才可以訪問，background都無權訪問，這些API包括：

* `chrome.devtools.panels`：面板相關；
* `chrome.devtools.inspectedWindow`：獲取被審查窗口的有關信息；
* `chrome.devtools.network`：獲取有關網絡請求的信息；

大部分擴展API都無法直接被`DevTools`頁面調用，但它可以像`content-script`一樣直接調用`chrome.extension`和`chrome.runtime`API，同時它也可以像`content-script`一樣使用Message交互的方式與background頁面進行通信。

### 實例：創建一個devtools擴展

首先，要針對開發者工具開發插件，需要在清單文件聲明如下：

```javascript
{
	// 只能指向一個HTML文件，不能是JS文件
	"devtools_page": "devtools.html"
}
```

這個`devtools.html`裡面一般什麼都沒有，就引入一個js：

```html
<!DOCTYPE html>
<html>
<head></head>
<body>
	<script type="text/javascript" src="js/devtools.js"></script>
</body>
</html>
```

可以看出來，其實真正代碼是`devtools.js`，html文件是“多餘”的，所以這裡覺得有點坑，`devtools_page`幹嘛不允許直接指定JS呢？

再來看devtools.js的代碼：

```javascript
// 創建自定義面板，同一個插件可以創建多個自定義面板
// 幾個參數依次為：panel標題、圖標（其實設置了也沒地方顯示）、要加載的頁面、加載成功後的回調
chrome.devtools.panels.create('MyPanel', 'img/icon.png', 'mypanel.html', function(panel)
{
	console.log('自定義面板創建成功！'); // 注意這個log一般看不到
});

// 創建自定義側邊欄
chrome.devtools.panels.elements.createSidebarPane("Images", function(sidebar)
{
	// sidebar.setPage('../sidebar.html'); // 指定加載某個頁面
	sidebar.setExpression('document.querySelectorAll("img")', 'All Images'); // 通過表達式來指定
	//sidebar.setObject({aaa: 111, bbb: 'Hello World!'}); // 直接設置顯示某個對象
});
```

setPage時的效果：

![](http://image.liuxianan.com/201706/20170613_194023_184_1728.png)

以下截圖示例的代碼：

![](http://image.liuxianan.com/201706/20170613_220345_133_1766.png)

```javascript
// 檢測jQuery
document.getElementById('check_jquery').addEventListener('click', function()
{
	// 訪問被檢查的頁面DOM需要使用inspectedWindow
	// 簡單例子：檢測被檢查頁面是否使用了jQuery
	chrome.devtools.inspectedWindow.eval("jQuery.fn.jquery", function(result, isException)
	{
		var html = '';
		if (isException) html = '當前頁面沒有使用jQuery。';
		else html = '當前頁面使用了jQuery，版本為：'+result;
		alert(html);
	});
});

// 打開某個資源
document.getElementById('open_resource').addEventListener('click', function()
{
	chrome.devtools.inspectedWindow.eval("window.location.href", function(result, isException)
	{
		chrome.devtools.panels.openResource(result, 20, function()
		{
			console.log('資源打開成功！');
		});
	});
});

// 審查元素
document.getElementById('test_inspect').addEventListener('click', function()
{
	chrome.devtools.inspectedWindow.eval("inspect(document.images[0])", function(result, isException){});
});

// 獲取所有資源
document.getElementById('get_all_resources').addEventListener('click', function()
{
	chrome.devtools.inspectedWindow.getResources(function(resources)
	{
		alert(JSON.stringify(resources));
	});
});
```

### 調試技巧

修改了devtools頁面的代碼時，需要先在 chrome://extensions 頁面按下`Ctrl+R`重新加載插件，然後關閉再打開開發者工具即可，無需刷新頁面（而且只刷新頁面不刷新開發者工具的話是不會生效的）。

由於devtools本身就是開發者工具頁面，所以幾乎沒有方法可以直接調試它，直接用 `chrome-extension://extid/devtools.html"`的方式打開頁面肯定報錯，因為不支持相關特殊API，只能先自己寫一些方法屏蔽這些錯誤，調試通了再放開。

## option(選項頁)

所謂`options`頁，就是插件的設置頁面，有2個入口，一個是右鍵圖標有一個“選項”菜單，還有一個在插件管理頁面：

![](http://image.liuxianan.com/201706/20170621_170046_846_5529.png)

![](http://image.liuxianan.com/201706/20170621_115902_196_9130.png)

在Chrome40以前，options頁面和其它普通頁面沒什麼區別，Chrome40以後則有了一些變化。

我們先看老版的[options](https://developer.chrome.com/extensions/options)：

```javascript
{
	// Chrome40以前的插件配置頁寫法
	"options_page": "options.html",
}
```

這個頁面裡面的內容就隨你自己發揮了，配置之後在插件管理頁就會看到一個`選項`按鈕入口，點進去就是打開一個網頁，沒啥好講的。

效果:

![](http://image.liuxianan.com/201706/20170621_115705_433_5886.png)

再來看新版的[optionsV2](https://developer.chrome.com/extensions/optionsV2)：

```javascript
{
	"options_ui":
	{
    	"page": "options.html",
		// 添加一些默認的樣式，推薦使用
    	"chrome_style": true
	},
}
```

`options.html`的代碼我們沒有任何改動，只是配置文件改了，之後效果如下：

![](http://image.liuxianan.com/201706/20170621_115809_750_1163.png)

看起來是不是高大上了？

幾點注意：

* 為了兼容，建議2種都寫，如果都寫了，Chrome40以後會默認讀取新版的方式；
* 新版options中不能使用alert；
* 數據存儲建議用chrome.storage，因為會隨用戶自動同步；

## omnibox

`omnibox`是向用戶提供搜索建議的一種方式。先來看個`gif`圖以便瞭解一下這東西到底是個什麼鬼：

![](http://image.liuxianan.com/201706/20170621_155455_980_5359.gif)

註冊某個關鍵字以觸發插件自己的搜索建議界面，然後可以任意發揮了。

首先，配置文件如下：

```javascript
{
	// 向地址欄註冊一個關鍵字以提供搜索建議，只能設置一個關鍵字
	"omnibox": { "keyword" : "go" },
}
```

然後`background.js`中註冊監聽事件：

```javascript
// omnibox 演示
chrome.omnibox.onInputChanged.addListener((text, suggest) => {
	console.log('inputChanged: ' + text);
	if(!text) return;
	if(text == '美女') {
		suggest([
			{content: '中國' + text, description: '你要找“中國美女”嗎？'},
			{content: '日本' + text, description: '你要找“日本美女”嗎？'},
			{content: '泰國' + text, description: '你要找“泰國美女或人妖”嗎？'},
			{content: '韓國' + text, description: '你要找“韓國美女”嗎？'}
		]);
	}
	else if(text == '微博') {
		suggest([
			{content: '新浪' + text, description: '新浪' + text},
			{content: '騰訊' + text, description: '騰訊' + text},
			{content: '搜狐' + text, description: '搜索' + text},
		]);
	}
	else {
		suggest([
			{content: '百度搜索 ' + text, description: '百度搜索 ' + text},
			{content: '谷歌搜索 ' + text, description: '谷歌搜索 ' + text},
		]);
	}
});

// 當用戶接收關鍵字建議時觸發
chrome.omnibox.onInputEntered.addListener((text) => {
    console.log('inputEntered: ' + text);
	if(!text) return;
	var href = '';
    if(text.endsWith('美女')) href = 'http://image.baidu.com/search/index?tn=baiduimage&ie=utf-8&word=' + text;
	else if(text.startsWith('百度搜索')) href = 'https://www.baidu.com/s?ie=UTF-8&wd=' + text.replace('百度搜索 ', '');
	else if(text.startsWith('谷歌搜索')) href = 'https://www.google.com.tw/search?q=' + text.replace('谷歌搜索 ', '');
	else href = 'https://www.baidu.com/s?ie=UTF-8&wd=' + text;
	openUrlCurrentTab(href);
});
// 獲取當前選項卡ID
function getCurrentTabId(callback)
{
	chrome.tabs.query({active: true, currentWindow: true}, function(tabs)
	{
		if(callback) callback(tabs.length ? tabs[0].id: null);
	});
}

// 當前標籤打開某個鏈接
function openUrlCurrentTab(url)
{
	getCurrentTabId(tabId => {
		chrome.tabs.update(tabId, {url: url});
	})
}
```


## 桌面通知

Chrome提供了一個`chrome.notifications`API以便插件推送桌面通知，暫未找到`chrome.notifications`和HTML5自帶的`Notification`的顯著區別及優勢。

在後台JS中，無論是使用`chrome.notifications`還是`Notification`都不需要申請權限（HTML5方式需要申請權限），直接使用即可。

最簡單的通知：

![](http://image.liuxianan.com/201705/20170531_193633_369_0274.png)

代碼：

```javascript
chrome.notifications.create(null, {
	type: 'basic',
	iconUrl: 'img/icon.png',
	title: '這是標題',
	message: '您剛才點擊了自定義右鍵菜單！'
});
```

通知的樣式可以很豐富：

![](http://image.liuxianan.com/201705/20170531_193836_583_4450.png)

這個沒有深入研究，有需要的可以去看官方文檔。

# 5種類型的JS對比

Chrome插件的JS主要可以分為這5類：`injected script`、`content-script`、`popup js`、`background js`和`devtools js`，

## 權限對比

| JS種類  | 可訪問的API  | DOM訪問情況 | JS訪問情況 | 直接跨域 |
| ------------ | ------------ | -------- | --------- | -------- |
| injected script  | 和普通JS無任何差別，不能訪問任何擴展API  | 可以訪問 | 可以訪問 | 不可以 |
| content script  | 只能訪問 extension、runtime等部分API  | 可以訪問 | 不可以 | 不可以 |
| popup js | 可訪問絕大部分API，除了devtools系列  | 不可直接訪問 | 不可以 | 可以 |
| background js | 可訪問絕大部分API，除了devtools系列  | 不可直接訪問 | 不可以 | 可以 |
| devtools js | 只能訪問 devtools、extension、runtime等部分API  | 可以 | 可以 | 不可以 |

## 調試方式對比

| JS類型 | 調試方式 | 圖片說明 |
| ------------ | ------------ | ------ |
| injected script | 直接普通的F12即可  | 懶得截圖 |
| content-script | 打開Console,如圖切換 | ![](http://image.liuxianan.com/201612/20161220_105526_629_8533.png) |
| popup-js | popup頁面右鍵審查元素 | ![](http://image.liuxianan.com/201612/20161220_105716_178_6900.png) |
| background |  插件管理頁點擊背景頁即可 | ![](http://image.liuxianan.com/201612/20161220_105811_922_5621.png) |
| devtools-js | 暫未找到有效方法 | - |


# 消息通信

通信主頁：https://developer.chrome.com/extensions/messaging

前面我們介紹了Chrome插件中存在的5種JS，那麼它們之間如何互相通信呢？下面先來系統概況一下，然後再分類細說。需要知道的是，popup和background其實幾乎可以視為一種東西，因為它們可訪問的API都一樣、通信機制一樣、都可以跨域。

## 互相通信概覽

註：`-`表示不存在或者無意義，或者待驗證。

|   | injected-script | content-script  | popup-js  | background-js  |
| ------------ | ------------ | ------------ | ------------ | ------------ |
| injected-script | - | window.postMessage | - | - |
| content-script  | window.postMessage | -  | chrome.runtime.sendMessage chrome.runtime.connect  | chrome.runtime.sendMessage chrome.runtime.connect  |
| popup-js  | - | chrome.tabs.sendMessage chrome.tabs.connect | - | chrome.extension. getBackgroundPage()  |
| background-js  | - | chrome.tabs.sendMessage chrome.tabs.connect | chrome.extension.getViews | - |
| devtools-js  | chrome.devtools. inspectedWindow.eval | - | chrome.runtime.sendMessage  | chrome.runtime.sendMessage  |

## 通信詳細介紹

### popup和background

popup可以直接調用background中的JS方法，也可以直接訪問background的DOM：

```javascript
// background.js
function test()
{
	alert('我是background！');
}

// popup.js
var bg = chrome.extension.getBackgroundPage();
bg.test(); // 訪問bg的函數
alert(bg.document.body.innerHTML); // 訪問bg的DOM
```

> 小插曲，今天碰到一個情況，發現popup無法獲取background的任何方法，找了半天才發現是因為background的js報錯了，而你如果不主動查看background的js的話，是看不到錯誤信息的，特此提醒。

至於`background`訪問`popup`如下（前提是`popup`已經打開）：

```javascript
var views = chrome.extension.getViews({type:'popup'});
if(views.length > 0) {
	console.log(views[0].location.href);
}
```

### popup或者bg向content主動發送消息

background.js或者popup.js：

```javascript
function sendMessageToContentScript(message, callback)
{
	chrome.tabs.query({active: true, currentWindow: true}, function(tabs)
	{
		chrome.tabs.sendMessage(tabs[0].id, message, function(response)
		{
			if(callback) callback(response);
		});
	});
}
sendMessageToContentScript({cmd:'test', value:'你好，我是popup！'}, function(response)
{
	console.log('來自content的回覆：'+response);
});
```

`content-script.js`接收：

```javascript
chrome.runtime.onMessage.addListener(function(request, sender, sendResponse)
{
	// console.log(sender.tab ?"from a content script:" + sender.tab.url :"from the extension");
	if(request.cmd == 'test') alert(request.value);
	sendResponse('我收到了你的消息！');
});
```

雙方通信直接發送的都是JSON對象，不是JSON字符串，所以無需解析，很方便（當然也可以直接發送字符串）。

> 網上有些老代碼中用的是`chrome.extension.onMessage`，沒有完全查清二者的區別(貌似是別名)，但是建議統一使用`chrome.runtime.onMessage`。

### content-script主動發消息給後台

content-script.js：

```javascript
chrome.runtime.sendMessage({greeting: '你好，我是content-script呀，我主動發消息給後台！'}, function(response) {
	console.log('收到來自後台的回覆：' + response);
});
```

background.js 或者 popup.js：

```javascript
// 監聽來自content-script的消息
chrome.runtime.onMessage.addListener(function(request, sender, sendResponse)
{
	console.log('收到來自content-script的消息：');
	console.log(request, sender, sendResponse);
	sendResponse('我是後台，我已收到你的消息：' + JSON.stringify(request));
});
```

注意事項：

* content_scripts向`popup`主動發消息的前提是popup必須打開！否則需要利用background作中轉；
* 如果background和popup同時監聽，那麼它們都可以同時收到消息，但是只有一個可以sendResponse，一個先發送了，那麼另外一個再發送就無效；

### injected script和content-script

`content-script`和頁面內的腳本（`injected-script`自然也屬於頁面內的腳本）之間唯一共享的東西就是頁面的DOM元素，有2種方法可以實現二者通訊：

1. 可以通過`window.postMessage`和`window.addEventListener`來實現二者消息通訊；
2. 通過自定義DOM事件來實現；

第一種方法（推薦）：

`injected-script`中：

```javascript
window.postMessage({"test": '你好！'}, '*');
```

content script中：

```javascript
window.addEventListener("message", function(e)
{
	console.log(e.data);
}, false);
```

第二種方法：

`injected-script`中：

```javascript
var customEvent = document.createEvent('Event');
customEvent.initEvent('myCustomEvent', true, true);
function fireCustomEvent(data) {
	hiddenDiv = document.getElementById('myCustomEventDiv');
	hiddenDiv.innerText = data
	hiddenDiv.dispatchEvent(customEvent);
}
fireCustomEvent('你好，我是普通JS！');
```

`content-script.js`中：

```javascript
var hiddenDiv = document.getElementById('myCustomEventDiv');
if(!hiddenDiv) {
	hiddenDiv = document.createElement('div');
	hiddenDiv.style.display = 'none';
	document.body.appendChild(hiddenDiv);
}
hiddenDiv.addEventListener('myCustomEvent', function() {
	var eventData = document.getElementById('myCustomEventDiv').innerText;
	console.log('收到自定義事件消息：' + eventData);
});
```

## 長連接和短連接

其實上面已經涉及到了，這裡再單獨說明一下。Chrome插件中有2種通信方式，一個是短連接（`chrome.tabs.sendMessage`和`chrome.runtime.sendMessage`），一個是長連接（`chrome.tabs.connect`和`chrome.runtime.connect`）。

短連接的話就是擠牙膏一樣，我發送一下，你收到了再回覆一下，如果對方不回覆，你只能重新發，而長連接類似`WebSocket`會一直建立連接，雙方可以隨時互發消息。

短連接上面已經有代碼示例了，這裡只講一下長連接。

popup.js：

```javascript
getCurrentTabId((tabId) => {
	var port = chrome.tabs.connect(tabId, {name: 'test-connect'});
	port.postMessage({question: '你是誰啊？'});
	port.onMessage.addListener(function(msg) {
		alert('收到消息：'+msg.answer);
		if(msg.answer && msg.answer.startsWith('我是'))
		{
			port.postMessage({question: '哦，原來是你啊！'});
		}
	});
});
```

content-script.js：

```javascript
// 監聽長連接
chrome.runtime.onConnect.addListener(function(port) {
	console.log(port);
	if(port.name == 'test-connect') {
		port.onMessage.addListener(function(msg) {
			console.log('收到長連接消息：', msg);
			if(msg.question == '你是誰啊？') port.postMessage({answer: '我是你爸！'});
		});
	}
});
```

# 其它補充

## 動態注入或執行JS

雖然在`background`和`popup`中無法直接訪問頁面DOM，但是可以通過`chrome.tabs.executeScript`來執行腳本，從而實現訪問web頁面的DOM（注意，這種方式也不能直接訪問頁面JS）。

示例`manifest.json`配置：

```javascript
{
	"name": "動態JS注入演示",
	...
	"permissions": [
		"tabs", "http://*/*", "https://*/*"
	],
	...
}
```

JS：

```javascript
// 動態執行JS代碼
chrome.tabs.executeScript(tabId, {code: 'document.body.style.backgroundColor="red"'});
// 動態執行JS文件
chrome.tabs.executeScript(tabId, {file: 'some-script.js'});
```

## 動態注入CSS

示例`manifest.json`配置：

```javascript
{
	"name": "動態CSS注入演示",
	...
	"permissions": [
		"tabs", "http://*/*", "https://*/*"
	],
	...
}
```

JS代碼：

```javascript
// 動態執行CSS代碼，TODO，這裡有待驗證
chrome.tabs.insertCSS(tabId, {code: 'xxx'});
// 動態執行CSS文件
chrome.tabs.insertCSS(tabId, {file: 'some-style.css'});
```


## 獲取當前窗口ID

```javascript
chrome.windows.getCurrent(function(currentWindow)
{
	console.log('當前窗口ID：' + currentWindow.id);
});
```

## 獲取當前標籤頁ID

一般有2種方法：

```javascript
// 獲取當前選項卡ID
function getCurrentTabId(callback)
{
	chrome.tabs.query({active: true, currentWindow: true}, function(tabs)
	{
		if(callback) callback(tabs.length ? tabs[0].id: null);
	});
}
```

獲取當前選項卡id的另一種方法，大部分時候都類似，只有少部分時候會不一樣（例如當窗口最小化時）
```javascript
// 獲取當前選項卡ID
function getCurrentTabId2()
{
	chrome.windows.getCurrent(function(currentWindow)
	{
		chrome.tabs.query({active: true, windowId: currentWindow.id}, function(tabs)
		{
			if(callback) callback(tabs.length ? tabs[0].id: null);
		});
	});
}
```

## 本地存儲

本地存儲建議用`chrome.storage`而不是普通的`localStorage`，區別有好幾點，個人認為最重要的2點區別是：

* `chrome.storage`是針對插件全局的，即使你在`background`中保存的數據，在`content-script`也能獲取到；
* `chrome.storage.sync`可以跟隨當前登錄用戶自動同步，這台電腦修改的設置會自動同步到其它電腦，很方便，如果沒有登錄或者未聯網則先保存到本地，等登錄了再同步至網絡；

需要聲明`storage`權限，有`chrome.storage.sync`和`chrome.storage.local`2種方式可供選擇，使用示例如下：

```javascript
// 讀取數據，第一個參數是指定要讀取的key以及設置默認值
chrome.storage.sync.get({color: 'red', age: 18}, function(items) {
	console.log(items.color, items.age);
});
// 保存數據
chrome.storage.sync.set({color: 'blue'}, function() {
	console.log('保存成功！');
});
```

## webRequest

通過webRequest系列API可以對HTTP請求進行任性地修改、定製，這裡通過`beforeRequest`來簡單演示一下它的冰山一角：

```javascript
//manifest.json
{
	// 權限申請
	"permissions":
	[
		"webRequest", // web請求
		"webRequestBlocking", // 阻塞式web請求
		"storage", // 插件本地存儲
		"http://*/*", // 可以通過executeScript或者insertCSS訪問的網站
		"https://*/*" // 可以通過executeScript或者insertCSS訪問的網站
	],
}


// background.js
// 是否顯示圖片
var showImage;
chrome.storage.sync.get({showImage: true}, function(items) {
	showImage = items.showImage;
});
// web請求監聽，最後一個參數表示阻塞式，需單獨聲明權限：webRequestBlocking
chrome.webRequest.onBeforeRequest.addListener(details => {
	// cancel 表示取消本次請求
	if(!showImage && details.type == 'image') return {cancel: true};
	// 簡單的音視頻檢測
	// 大部分網站視頻的type並不是media，且視頻做了防下載處理，所以這裡僅僅是為了演示效果，無實際意義
	if(details.type == 'media') {
		chrome.notifications.create(null, {
			type: 'basic',
			iconUrl: 'img/icon.png',
			title: '檢測到音視頻',
			message: '音視頻地址：' + details.url,
		});
	}
}, {urls: ["<all_urls>"]}, ["blocking"]);
```

## 國際化

插件根目錄新建一個名為`_locales`的文件夾，再在下面新建一些語言的文件夾，如`en`、`zh_CN`、`zh_TW`，然後再在每個文件夾放入一個`messages.json`，同時必須在清單文件中設置`default_locale`。

`_locales\en\messages.json`內容：

```javascript
{
	"pluginDesc": {"message": "A simple chrome extension demo"},
	"helloWorld": {"message": "Hello World!"}
}
```

`_locales\zh_CN\messages.json`內容：

```javascript
{
	"pluginDesc": {"message": "一個簡單的Chrome插件demo"},
	"helloWorld": {"message": "你好啊，世界！"}
}
```

在`manifest.json`和`CSS`文件中通過`__MSG_messagename__`引入，如：

```javascript
{
	"description": "__MSG_pluginDesc__",
	// 默認語言
	"default_locale": "zh_CN",
}
```

JS中則直接`chrome.i18n.getMessage("helloWorld")`。

測試時，通過給chrome建立一個不同的快捷方式`chrome.exe --lang=en`來切換語言，如：

![](http://image.liuxianan.com/201706/20170621_180606_759_2394.png)

英文效果：

![](http://image.liuxianan.com/201706/20170621_175733_172_5903.png)

中文效果：

![](http://image.liuxianan.com/201706/20170621_175621_269_0466.png)

## API總結

比較常用用的一些API系列：

* chrome.tabs
* chrome.runtime
* chrome.webRequest
* chrome.window
* chrome.storage
* chrome.contextMenus
* chrome.devtools
* chrome.extension

# 經驗總結

## 查看已安裝插件路徑

已安裝的插件源碼路徑：`C:\Users\用戶名\AppData\Local\Google\Chrome\User Data\Default\Extensions`，每一個插件被放在以插件ID為名的文件夾裡面，想要學習某個插件的某個功能是如何實現的，看人家的源碼是最好的方法了：

![](http://image.liuxianan.com/201706/20170601_100200_647_6507.png)

如何查看某個插件的ID？進入 chrome://extensions ，然後勾線開發者模式即可看到了。

![](http://image.liuxianan.com/201706/20170601_100408_338_3095.png)

## 特別注意background的報錯

很多時候你發現你的代碼會莫名其妙的失效，找來找去又找不到原因，這時打開background的控制台才發現原來某個地方寫錯了導致代碼沒生效，正式由於background報錯的隱蔽性(需要主動打開對應的控制台才能看到錯誤)，所以特別注意這點。

## 如何讓popup頁面不關閉

在對popup頁面審查元素的時候popup會被強制打開無法關閉，只有控制台關閉了才可以關閉popup，原因很簡單：如果popup關閉了控制台就沒用了。這種方法在某些情況下很實用！

## 不支持內聯JavaScript的執行

也就是不支持將js直接寫在html中，比如：

```html
<input id="btn" type="button" value="收藏" onclick="test()"/>
```

報錯如下：

	Refused to execute inline event handler because it violates the following Content Security Policy directive: "script-src 'self' blob: filesystem: chrome-extension-resource:". Either the 'unsafe-inline' keyword, a hash ('sha256-...'), or a nonce ('nonce-...') is required to enable inline execution.

解決方法就是用JS綁定事件：

```javascript
$('#btn').on('click', function(){alert('測試')});
```

另外，對於A標籤，這樣寫`href="javascript:;"`然後用JS綁定事件雖然控制台會報錯，但是不受影響，當然強迫症患者受不了的話只能寫成`href="#"`了。

如果這樣寫：

	<a href="javascript:;" id="get_secret">請求secret</a>

報錯如下：

	Refused to execute JavaScript URL because it violates the following Content Security Policy directive: "script-src 'self' blob: filesystem: chrome-extension-resource:". Either the 'unsafe-inline' keyword, a hash ('sha256-...'), or a nonce ('nonce-...') is required to enable inline execution.

## 注入CSS的時候必須小心

由於通過`content_scripts`注入的CSS優先級非常高，幾乎僅次於瀏覽器默認樣式，稍不注意可能就會影響一些網站的展示效果，所以儘量不要寫一些影響全局的樣式。

之所以強調這個，是因為這個帶來的問題非常隱蔽，不太容易找到，可能你正在寫某個網頁，昨天樣式還是好好的，怎麼今天就突然不行了？然後你辛辛苦苦找來找去，找了半天才發現竟然是因為插件裡面的一個樣式影響的！

![](http://image.liuxianan.com/201706/20170620_175530_598_9800.png)


# 打包與發佈

打包的話直接在插件管理頁有一個打包按鈕：

![](http://image.liuxianan.com/201706/20170621_181130_362_3360.png)

然後會生成一個`.crx`文件，要發佈到Google應用商店的話需要先登錄你的Google賬號，然後花5個$註冊為開發者，本人太窮，就懶得親自驗證了，有發佈需求的自己去整吧。

![](http://image.liuxianan.com/201707/20170710_221653_875_3099.png)

# 參考

## 官方資料

推薦查看官方文檔，雖然是英文，但是全且新，國內的中文資料都比較舊（注意以下全部需要翻牆）：

* [Chrome插件官方文檔主頁](https://developer.chrome.com/extensions)
* [Chrome插件官方示例](https://developer.chrome.com/extensions/samples)
* [manifest清單文件](https://developer.chrome.com/extensions/manifest)
* [permissions權限](https://developer.chrome.com/extensions/permissions)
* [chrome.xxx.api文檔](https://developer.chrome.com/extensions/api_index)
* [模糊匹配規則語法詳解](https://developer.chrome.com/extensions/match_patterns)

## 第三方資料

部分中文資料，不是特別推薦：

* [360安全瀏覽器開發文檔](http://open.se.360.cn/open/extension_dev/overview.html)
* [360極速瀏覽器Chrome擴展開發文檔](http://open.chrome.360.cn/extension_dev/overview.html)
* [Chrome擴展開發極客系列博客](http://www.cnblogs.com/champagne/p/)

## 附圖

附圖：Chrome高清png格式logo：

![](http://image.liuxianan.com/201706/20170619_113331_710_1132.png)