# Orxan Mammadov

**Senior software engineer** · Baku, Azerbaijan

I build developer tools and UI components. My open source work focuses on bugs that surface when code runs under a different clock, locale, or input method. I use regression tests to capture the conditions that trigger them.

## Selected merged pull requests

| Project | What changed |
| :--- | :--- |
| [LRU Cache](https://github.com/isaacs/node-lru-cache/pull/448) | Restored cache entries now expire on schedule even when their start timestamp is zero and the destination uses a different clock. |
| [Jint](https://github.com/sebastienros/jint/pull/5136) | JavaScript dates with offsets like `GMT+0530` now resolve to the correct instant in .NET. |
| [node-glob](https://github.com/isaacs/node-glob/pull/676) | Aligned `hasMagic()` with file matching for patterns that start with `#` or `!`. |
| [Cheerio](https://github.com/cheeriojs/cheerio/pull/5946) | Fixed form serialization so standalone carriage returns produce the same CRLF line breaks as other newlines. |
| [rc-slider](https://github.com/react-component/slider/pull/1124) | Restored the change completion event so apps can save range edits made with Delete or Backspace. |
| [ng-select](https://github.com/ng-select/ng-select/pull/2942) | Fixed case-insensitive search so typing `inbox` finds `INBOX` in Turkish and Azerbaijani browsers. |

<details>
<summary>More merged contributions by area</summary>

**UI and localization**<br>
[Ant Design](https://github.com/ant-design/ant-design/pull/60318) and [Ant Design time picker](https://github.com/ant-design/ant-design/pull/60319) · [Vuetify](https://github.com/vuetifyjs/vuetify/pull/23569) · [Marked](https://github.com/markedjs/marked/pull/4543) · [rc-switch](https://github.com/react-component/switch/pull/185) · [rc-pagination](https://github.com/react-component/pagination/pull/740) · [Summernote](https://github.com/summernote/summernote/pull/4832)

**Runtime and file handling**<br>
[Minimatch](https://github.com/isaacs/minimatch/pull/363) · [Path Scurry](https://github.com/isaacs/path-scurry/pull/36) · [parse-duration](https://github.com/jkroso/parse-duration/pull/98) · [Fluid](https://github.com/sebastienros/fluid/pull/1340)

**Developer tools and data processing**<br>
[Hutool](https://github.com/chinabugotech/hutool/pull/4495) · [Pygments](https://github.com/pygments/pygments/pull/3829) · [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/9970) · [Flisk CLI](https://github.com/flisk-sh/flisk-cli/pull/1380) · [Pyexcel](https://github.com/pyexcel/pyexcel/pull/345) · [Pyexcel IO](https://github.com/pyexcel/pyexcel-io/pull/140) · [PrimeLocale generation](https://github.com/primefaces/primelocale/pull/293) and [translation](https://github.com/primefaces/primelocale/pull/294)

**Validation and localization**<br>
[jQuery Validation](https://github.com/jquery-validation/jquery-validation/pull/2549) · [Gookit Validate](https://github.com/gookit/validate/pull/416) · [Livewire PowerGrid](https://github.com/Power-Components/livewire-powergrid/pull/2214) · [tarteaucitron.js](https://github.com/AmauriC/tarteaucitron.js/pull/1427)

</details>

[View all my merged pull requests in other repositories →](https://github.com/search?q=is%3Apr+author%3Aorxanmammadov+is%3Amerged+-user%3Aorxanmammadov&type=pullrequests)
