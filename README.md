# Orxan Mammadov

I build tools for multilingual apps and fix bugs in JavaScript libraries. I work a lot with Turkish and Azerbaijani, where even a single letter can change how search behaves.

## [DizeLint](https://github.com/orxanmammadov/dizelint)

A translation can read perfectly and still break an app. If `Hello, {{name}}` becomes `Merhaba, {{ad}}`, the app still supplies `name`. I built DizeLint to catch mistakes like this before release.

[Try the offline editor](https://github.com/orxanmammadov/dizelint#try-it-offline) · [Check translations in GitHub Actions](https://github.com/orxanmammadov/dizelint#check-a-pull-request-with-github-actions)

## Selected contributions

| Project | What I fixed |
| --- | --- |
| [ng-select](https://github.com/ng-select/ng-select/pull/2942) | Made case-insensitive search work in browsers set to Turkish or Azerbaijani. |
| [node-lru-cache](https://github.com/isaacs/node-lru-cache/pull/448) | Preserved timestamps set to the Unix epoch when loading cached entries. |
| [rc-slider](https://github.com/react-component/slider/pull/1124) | Made the slider notify listeners when a keyboard deletion finishes. |
| [Ant Design](https://github.com/ant-design/ant-design/pull/60319) | Corrected Azerbaijani labels in the time picker and transfer components. |

[Browse my merged pull requests](https://github.com/pulls?q=is%3Apr+author%3Aorxanmammadov+is%3Amerged+is%3Apublic)