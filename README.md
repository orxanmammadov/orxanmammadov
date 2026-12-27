# Orxan Mammadov

I build tools for multilingual apps and fix bugs in JavaScript libraries. I work a lot with Turkish and Azerbaijani, where even a single letter can change how search behaves.

## [DizeLint](https://github.com/orxanmammadov/dizelint)

A translation can read perfectly and still break an app. If `Hello, {{name}}` becomes `Merhaba, {{ad}}`, the app still supplies `name`. I built DizeLint to catch mistakes like this before release.

It can also check a public GitHub project without a clone. For example, [see the state of NewPipe's translations](https://orxanmammadov.github.io/dizelint/#TeamNewPipe/NewPipe).

[Try DizeLint in your browser](https://orxanmammadov.github.io/dizelint/) · [Check translations in GitHub Actions](https://github.com/orxanmammadov/dizelint#check-a-pull-request-with-github-actions)

## Selected contributions

| Project | What I fixed |
| --- | --- |
| [ng-select](https://github.com/ng-select/ng-select/pull/2942) | Made case-insensitive search work in browsers set to Turkish or Azerbaijani. |
| [minimatch](https://github.com/isaacs/minimatch/pull/363) | Expanded brace patterns that contain a line break, so the files they name are matched. |
| [node-glob](https://github.com/isaacs/node-glob/pull/676) | Made `hasMagic` follow the same syntax rules as `glob` itself. |
| [node-lru-cache](https://github.com/isaacs/node-lru-cache/pull/448) | Preserved timestamps set to the Unix epoch when loading cached entries. |
| [rc-slider](https://github.com/react-component/slider/pull/1124) | Made the slider notify listeners when a keyboard deletion finishes. |
| [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/9970) | Stopped a language filter from deleting rows of the README translation tables. |
| [Fluid](https://github.com/sebastienros/fluid/pull/1340) | Separated words with a dash in the `handleize` filter of this .NET template engine. |
| [Ant Design](https://github.com/ant-design/ant-design/pull/60319) | Corrected Azerbaijani labels in the time picker and transfer components. |

[Browse my merged pull requests](https://github.com/search?q=is%3Apr+author%3Aorxanmammadov+is%3Amerged+-user%3Aorxanmammadov&type=pullrequests)