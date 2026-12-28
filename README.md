<img src="images/app-icon.png" width="96" alt="">

# 又譯 Anew

[繁體中文](#繁體中文) · [简体中文](#简体中文) · [English](#english)

## 繁體中文

Mac 上的翻譯工具。在你正在用的 App 裡選一段字，譯文就出現在旁邊。裝好就用有道翻譯；加了自己的 AI 密鑰，還可以換一個模型或譯法再譯一次，幾個版本並排比較。

![選了一段英文郵件，下面的小面板顯示中文譯文](images/panel-zh-Hant.png)

圖裡選的是 Claude。沒有密鑰時由有道翻譯，「Claude Sonnet 5.6」那裡寫的是「有道機器翻譯」。

### 下載和安裝

需要 Apple 晶片（M1 或之後）的 Mac，macOS 26 或以上。在左上角蘋果選單的「關於這台 Mac」可以看到。

**[下載最新版](https://github.com/victoryuanxichen/anew-releases/releases/latest)**：在那一頁下方的 Assets 裡按 `Anew-….dmg`，不是 Source code。

1. 打開下載的檔案，把「又譯」（或 Anew）拖到 Applications（應用程式），再從那裡打開。
2. macOS 會說「未打開」（香港版「未開啟」），並說無法驗證它是不是惡意軟件。沒有向 Apple 付費登記的 App 都會這樣，不是查到了什麼。確定是從這一頁下載的，才繼續：
   - 按「完成」，**不要按「丟到垃圾桶」**（香港版「移至垃圾桶」）。
   - 打開「系統設定」→「隱私權與安全性」（香港版「私隱與保安」），往下找到「已阻擋…」那一行，按「強制打開」（或「強制開啟」）。
   - macOS 會再問一次，可能還要你輸入這台 Mac 的密碼。
3. 歡迎視窗會帶你打開一個開關，讓又譯讀到你選的字。開關的名字因 macOS 版本而異，照歡迎視窗寫的找。macOS 會警告說這樣的 App 可以控制你的 Mac；每個要這項權限的 App 都一樣。又譯用它讀你選的字和換上譯文，不記錄你打了什麼。

試一次：在任何網頁選一句英文，按住 Option（⌥）再按 D。

### 怎樣用

又譯平時在選單列的「又」裡，Dock 上沒有圖標。設定在「又」→「資料庫與設定…」。歡迎視窗只出現一次；之後「平時譯成」在「默認組合」頁改，「自動檢查更新」在「一般」頁改。

看不到「又」（選單列太滿，或被瀏海擋住）？從「應用程式」打開又譯，視窗就會出現；沒有的話，再打開一次。

下面的 ⌥ 是 Option 鍵，⇧ 是 Shift 鍵。

| 操作 | 作用 |
| --- | --- |
| 用鼠標選字，停在旁邊的小圖標上；或按 ⌥D | 翻譯選取的文字 |
| ⌥S，再框一塊或點一個視窗 | 翻譯畫面上選不了的字，例如圖片裡的字和字幕。有些 App 不交出選取的文字，也可以用它 |
| ⌥⇧S，再框一塊或點一個視窗 | 譯文蓋在原文上，可以邊滾動邊看。試用中 |
| 選取自己寫的字，按 ⌥V | 換成譯文，⌘Z 還原。有些 App 要再按一次 ⌥V 才換，有些不能換 |
| ⌥A | 打開空白面板，自己輸入 |
| 在面板外面點一下，或按 Esc | 關閉 |

**比較兩個模型或譯法**（AI 要密鑰）：點譯文上面的模型，或旁邊的 prompt（譯法，例如「自然」），選另一個，再按譯文下面的「並排」。想一次比幾個：在換模型或換 prompt 的清單最下面選「對照…」，勾好，按「翻譯 … 個並排」。

第一次用 ⌥S 或 ⌥⇧S，macOS 會要「螢幕與系統錄音」的權限，又譯會帶著你做。又譯不錄音；字在你的 Mac 上認出，圖片不儲存，也不送出。

### 引擎和密鑰

- **有道**：不用密鑰。又譯用的是有道網頁版的服務，隨時可能失效。
- **Claude、DeepSeek、OpenAI**：要一個 API 密鑰，就是在他們的網站申請的一串字，按用量收費，和 ChatGPT Plus 之類的月費是兩回事。在「資料庫與設定…」的「引擎與密鑰」頁按「取得密鑰」，再填進去。密鑰只存在你的 Mac 的鑰匙圈。這些服務不是每個地區都能用。
- **本機**：macOS 自己的翻譯。沒有網絡也能用，但要先到「系統設定」→「語言與地區」→「翻譯語言…」下載好要用的語言。錯誤較多，你按了才用。

### 你的文字去了哪裡

- 要翻譯的文字，從你的 Mac 直接送到翻譯服務：開始時是有道，之後是你選的那一個。用「本機」就不送出。又譯沒有自己的伺服器，也不做統計。
- 你要求之前，你的文字不會送出。小圖標開著時，又譯會先讀一下你選的字，才決定要不要顯示；你不理它，文字就丟掉。
- ⌥⇧S 開著時，框住的地方看得見的字都會送出，連側邊欄和聊天裡的名字，滾動或點擊後新出現的也是。再按一次就停。
- 單詞默認先查有道詞典，即使句子用的是 AI。可以在「默認組合」關掉。
- 歷史存在你的 Mac，可以刪除或關掉。

### 先知道這些

- 這是早期版本，到現在只在一台 Mac、macOS 27.3 上用過。
- ⌥V 還沒有在真的 App 裡試過。先用不要緊的字試，送出之前看一眼。
- Claude 用真的密鑰試過，DeepSeek 和 OpenAI 還沒有。

### 有東西不對勁？

在「資料庫與設定…」的「一般」頁最下面按「寫報告」。看過之後，選一個辦法：

- 按「複製報告」，貼給介紹你用又譯的人。
- 按「在 GitHub 回報」：報告會複製好，瀏覽器打開一張表，貼上去，在那裡送出。要有 GitHub 帳戶；送出的東西，任何人都看得到。

又譯不會自己送出。

### 更新

**「自動檢查更新」默認開著，可以關。** 第一次打開時，它在歡迎視窗最下面；關掉那個視窗之前，又譯什麼都不查。開著，它就每天向 GitHub 問一次，不附帶你的任何資料，GitHub 看得到你的網絡地址；關著就不問。之後在「一般」頁改。有新版時，「又」上會有一個小點：點「又」，選「有新版…」，按了「更新」才會下載。

設定和歷史都會留著；填過的密鑰，macOS 會各問一次。

在又譯裡更新還沒有真的用過。不行的話，在這一頁下載新的，換掉舊的。

### 移除又譯

只拖到垃圾桶的話，歷史和設定會留在這台 Mac，密鑰會留在鑰匙圈。先在「資料庫與設定…」清掉：

1. 「歷史」頁：按「清除…」，再按「全部清除」，不能復原。
2. 「引擎與密鑰」頁：每個密鑰按「移除…」。
3. 「一般」頁：關掉「登入時啟動」。
4. 點「又」，選「結束又譯」，再把「應用程式」裡的又譯拖到垃圾桶。

連設定和自己寫的 prompt 也不要：在 Finder 按 ⇧⌘G，輸入 `~/Library/Application Support`，按 Return，只把 `app.youyi.anew` 拖到垃圾桶。其他的屬於別的 App，不要動。

### 授權

可以自己免費使用，請不要轉發或修改。想給朋友用，把這一頁的地址給他們就行。

---

## 简体中文

Mac 上的翻译工具。在你正在用的 App 里选一段字，译文就出现在旁边。装好就用有道翻译；加了自己的 AI 密钥，还可以换一个模型或译法再译一次，几个版本并排比较。

![选了一段英文邮件，下面的小面板显示中文译文](images/panel-zh-Hans.png)

图里选的是 Claude。没有密钥时由有道翻译，“Claude Sonnet 5.6”那里写的是“有道机器翻译”。

### 下载和安装

需要 Apple 芯片（M1 或更新）的 Mac，macOS 26 或更高版本。在左上角苹果菜单的“关于本机”可以看到。

**[下载最新版](https://github.com/victoryuanxichen/anew-releases/releases/latest)**：在那一页下方的 Assets 里点 `Anew-….dmg`，不是 Source code。GitHub 有时很慢或打不开，过一会儿再试。

1. 打开下载的文件，把“又译”（或 Anew）拖到 Applications（应用程序），再从那里打开。
2. macOS 会说“未打开”，并说无法验证它是否包含恶意软件。没有向 Apple 付费注册的 App 都会这样，不是查到了什么。确定是从这一页下载的，才继续：
   - 点“完成”，**不要点“移到废纸篓”**。
   - 打开“系统设置”→“隐私与安全”（有的版本叫“隐私与安全性”），往下找到“已阻止…”那一行，点“仍要打开”。
   - macOS 会再问一次，可能还要你输入这台 Mac 的密码。
3. 欢迎窗口会带你打开一个开关，让又译读到你选的字。开关的名字因 macOS 版本而异，照欢迎窗口写的找。macOS 会警告说这样的 App 可以控制你的 Mac；每个要这项权限的 App 都一样。又译用它读取你选的字和换上译文，不记录你打了什么。

试一次：在任何网页选一句英文，按住 Option（⌥）再按 D。

### 怎样用

又译平时在菜单栏的“又”里，程序坞上没有图标。设置在“又”→“资料库与设置…”。欢迎窗口只出现一次；之后“平时译成”在“默认组合”页改，“自动检查更新”在“通用”页改。

看不到“又”（菜单栏太满，或被刘海挡住）？从“应用程序”打开又译，窗口就会出现；没有的话，再打开一次。

下面的 ⌥ 是 Option 键，⇧ 是 Shift 键。

| 操作 | 作用 |
| --- | --- |
| 用鼠标选字，停在旁边的小图标上；或按 ⌥D | 翻译选中的文字 |
| ⌥S，再框一块或点一个窗口 | 翻译画面上选不了的字，例如图片里的字和字幕。有些 App 不交出选中的文字，也可以用它 |
| ⌥⇧S，再框一块或点一个窗口 | 译文盖在原文上，可以边滚动边看。试用中 |
| 选中自己写的字，按 ⌥V | 换成译文，⌘Z 还原。有些 App 要再按一次 ⌥V 才换，有些不能换 |
| ⌥A | 打开空白面板，自己输入 |
| 在面板外面点一下，或按 Esc | 关闭 |

**比较两个模型或译法**（AI 要密钥）：点译文上面的模型，或旁边的提示词（译法，例如“自然”），选另一个，再点译文下面的“并排”。想一次比几个：在换模型或换提示词的列表最下面选“对照…”，勾好，点“翻译 … 个并排”。

第一次用 ⌥S 或 ⌥⇧S，macOS 会要“录屏与系统录音”的权限，又译会带着你做。又译不录音；字在你的 Mac 上识别，图片不保存，也不发送。

### 引擎和密钥

- **有道**：不用密钥。又译用的是有道网页版的服务，随时可能失效。
- **Claude、DeepSeek、OpenAI**：要一个 API 密钥，就是在他们的网站申请的一串字符，按用量收费，和 ChatGPT Plus 之类的月费是两回事。在“资料库与设置…”的“引擎与密钥”页点“获取密钥”，再填进去。密钥只存在你的 Mac 的钥匙串。这些服务不是每个地区都能用。
- **本机**：macOS 自己的翻译。没有网络也能用，但要先到“系统设置”→“语言与地区”→“翻译语言…”下载好要用的语言。错误较多，你点了才用。

### 你的文字去了哪里

- 要翻译的文字，从你的 Mac 直接发送到翻译服务：开始时是有道，之后是你选的那一个。用“本机”就不发送。又译没有自己的服务器，也不做统计。
- 你要求之前，你的文字不会发送。小图标开着时，又译会先读一下你选的字，才决定要不要显示；你不理它，文字就丢掉。
- ⌥⇧S 开着时，框住的地方看得见的字都会发送，连侧边栏和聊天里的名字，滚动或点击后新出现的也是。再按一次就停。
- 单词默认先查有道词典，即使句子用的是 AI。可以在“默认组合”关掉。
- 历史存在你的 Mac，可以删除或关掉。

### 先知道这些

- 这是早期版本，到现在只在一台 Mac、macOS 27.3 上用过。
- ⌥V 还没有在真的 App 里试过。先用不要紧的字试，发出去之前看一眼。
- Claude 用真的密钥试过，DeepSeek 和 OpenAI 还没有。

### 有东西不对劲？

在“资料库与设置…”的“通用”页最下面点“写报告”。看过之后，选一个办法：

- 点“复制报告”，粘贴给介绍你用又译的人。
- 点“在 GitHub 反馈”：报告会复制好，浏览器打开一张表，粘贴上去，在那里提交。需要 GitHub 账户；提交的内容任何人都能看到。

又译不会自己发送。

### 更新

**“自动检查更新”默认开着，可以关。** 第一次打开时，它在欢迎窗口最下面；关掉那个窗口之前，又译什么都不查。开着，它就每天向 GitHub 问一次，不附带你的任何资料，GitHub 看得到你的网络地址；关着就不问。之后在“通用”页改。有新版时，“又”上会有一个小点：点“又”，选“有新版…”，点了“更新”才会下载。

设置和历史都会留着；填过的密钥，macOS 会各问一次。

在又译里更新还没有真的用过。不行的话，在这一页下载新的，换掉旧的。

### 移除又译

只拖到废纸篓的话，历史和设置会留在这台 Mac，密钥会留在钥匙串。先在“资料库与设置…”清掉：

1. “历史”页：点“清除…”，再点“全部清除”，不能恢复。
2. “引擎与密钥”页：每个密钥点“移除…”。
3. “通用”页：关掉“登录时启动”。
4. 点“又”，选“退出又译”，再把“应用程序”里的又译拖到废纸篓。

连设置和自己写的提示词也不要：在访达按 ⇧⌘G，输入 `~/Library/Application Support`，按 Return，只把 `app.youyi.anew` 拖到废纸篓。其他的属于别的 App，不要动。

### 授权

可以自己免费使用，请不要转发或修改。想给朋友用，把这一页的地址给他们就行。

---

## English

A translator for the Mac. Select text in the app you are using, and the translation appears beside it. It works at once with Youdao. With your own key for an AI service you can translate again with another model or prompt, and compare the versions side by side.

![A Chinese chat message is selected, and a small panel below it shows the English translation](images/panel-en.png)

Claude is chosen in this picture. Without a key Youdao translates, and “Youdao machine translation” stands where “Claude Sonnet 5.6” is.

### Download and install

You need a Mac with Apple silicon (M1 or later) and macOS 26 or later. About This Mac in the Apple menu tells you.

**[Download the latest version](https://github.com/victoryuanxichen/anew-releases/releases/latest)**: under Assets on that page, click `Anew-….dmg`, not Source code.

1. Open the file, drag Anew onto Applications, and open it from there.
2. macOS will say “Anew” Not Opened, and that Apple could not check it for malware. It says this about every app whose maker has not paid to register with Apple; it does not mean that something was found. Go on only if you downloaded the file from this page:
   - Click Done, **not Move to Trash**.
   - Open System Settings > Privacy & Security, scroll down to “Anew” was blocked, and click Open Anyway.
   - macOS asks once more, and may want the password of your Mac.
3. The welcome window helps you turn on a switch that lets Anew read the text you select. The name of the switch depends on the version of macOS; look for the one in the welcome window. macOS warns that such an app can control your Mac; it says so about every app that needs this switch. Anew uses it to read what you select and to replace it when you ask. It does not record what you type.

Anew starts out translating Chinese into English and everything else into Traditional Chinese. The welcome window, which comes only once, lets you change this under “Usually translate into”; later, the Defaults page does.

Try it: select a Chinese sentence on any web page, hold Option (⌥) and press D.

### How to use it

Anew lives in the menu bar, as the character 又, and has no icon in the Dock. Click 又 and choose “Library and Settings…” to change anything.

Cannot see 又, because the menu bar is full or the notch hides it? Open Anew from Applications, and a window appears. If not, open it once more.

⌥ is the Option key, ⇧ is Shift.

| Do this | What happens |
| --- | --- |
| Select text with the mouse and rest on the small icon beside it, or press ⌥D | The text is translated |
| ⌥S, then mark an area or click a window | Translates text you cannot select, such as text in pictures and subtitles, or in apps where the icon stays away |
| ⌥⇧S, then mark an area or click a window | The translation covers the original while you read and scroll. Experimental |
| Select your own text and press ⌥V | The translation takes its place, and ⌘Z undoes it. Some apps need ⌥V once more, and some do not allow it |
| ⌥A | Opens an empty panel to type into |
| Click outside the panel, or press Esc | Closes it |

**To compare two models or prompts** (an AI needs a key): click the model above the translation, or the prompt beside it, such as “Natural”, and choose another. Then click “Side by Side” below the text. For several at once, choose “Compare…” at the bottom of the list of models or prompts, tick what you want, and click “Translate … Side by Side”.

The first time you use ⌥S or ⌥⇧S, macOS asks for “Screen & System Audio Recording”. Anew leads you through it. It records no sound. The text is recognised on your Mac, and the picture is neither kept nor sent.

### Engines and keys

- **Youdao**, a Chinese translation service, needs no key. Anew uses the service behind Youdao's web page, which can stop working at any time.
- **Claude, DeepSeek and OpenAI** need an API key: a code you get on their website and pay for by use. A monthly plan such as ChatGPT Plus does not include it. Click “Get a Key” on the “Engines and Keys” page in “Library and Settings…”, then enter it there. The key is kept only in the keychain of your Mac. These services are not available everywhere.
- **This Mac** is the translation built into macOS. It works without a network, once you have downloaded the languages you need: System Settings > Language & Region > “Translation Languages…”. It makes more mistakes, and is used only when you click it.

### Where your text goes

- Text to be translated goes straight from your Mac to the translation service: Youdao at first, later the one you choose. With This Mac, nothing is sent. Anew has no server of its own and collects no statistics.
- None of your text is sent before you ask. While the small icon is on, Anew looks at text you select with the mouse, to decide whether to show it. If you ignore the icon, the text is dropped.
- While ⌥⇧S is on, all text in sight in the marked area is sent, even names in side bars and chats, and so is what appears when you scroll or click. Press it again to stop.
- Single words go to Youdao's dictionary first, even if an AI translates your sentences. You can turn that off on the Defaults page.
- The history stays on your Mac. You can delete it or turn it off.

### Good to know

- This is an early version. So far it has been used on one Mac only, with macOS 27.3.
- ⌥V has not been tried in real apps yet. Try it first on text that does not matter, and check the result before you send it.
- Claude has been tried with a real key; DeepSeek and OpenAI have not.

### Something not right?

In “Library and Settings…”, at the bottom of the General page, click “Write Report”. Read it, then do one of these:

- Click “Copy Report” and give it to the person who gave you Anew.
- Click “Report on GitHub”. The report is copied and a form opens in your browser: paste it there and submit it. This needs a GitHub account, and anyone can read what you submit.

Nothing is sent by itself.

### Updates

**“Check for updates automatically” is on by default, and you can turn it off.** When you first open Anew, the switch is at the bottom of the welcome window, and nothing is checked until you close that window. While it is on, Anew asks GitHub once a day. Nothing about you goes along; GitHub sees your network address. While it is off, Anew does not ask. Later, the switch is on the General page. When there is a new version, a small dot appears on 又: click 又, then “Version … Is Available”. Nothing is downloaded before you click Update.

Your settings and history stay. macOS asks once for each key you have entered.

Updating inside Anew has not been used for real yet. If it fails, download the new version here and replace the old one.

### Removing Anew

If you only drag it to the Trash, the history and settings stay on your Mac, and your keys in the keychain. First clear them in “Library and Settings…”:

1. History page: click “Clear…”, then “Clear Everything”. This cannot be undone.
2. Engines and Keys page: click “Remove…” for each key.
3. General page: turn off “Open at login”.
4. Click 又, choose “Quit Anew”, and drag Anew from Applications to the Trash.

To delete your settings and prompts as well, press ⇧⌘G in the Finder, type `~/Library/Application Support`, press Return, and drag only the folder `app.youyi.anew` to the Trash. The others belong to other apps; leave them alone.

### Licence

You may use this app yourself, free of charge. Please do not pass it on or change it. If a friend wants it, send the address of this page.
