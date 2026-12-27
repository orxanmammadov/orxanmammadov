# Orxan Mammadov

Software engineer in Baku, Azerbaijan. I build small developer tools that catch problems other checks miss, and I fix bugs in the open source libraries around them.

[![DizeLint finds broken translations in an app](https://raw.githubusercontent.com/orxanmammadov/dizelint/main/preview.png)](https://orxanmammadov.github.io/dizelint/)

## Tools

### [DizeLint](https://github.com/orxanmammadov/dizelint)

Finds translations that are broken, missing or older than their original text, and variables that the code never fills in. Reads the language files of web, Android, iOS, Flutter, Laravel and Rails apps.

```sh
npx dizelint
```

[Try it in the browser](https://orxanmammadov.github.io/dizelint/) · [npm](https://www.npmjs.com/package/dizelint) · [GitHub Marketplace](https://github.com/marketplace/actions/dizelint-locale-review) · JavaScript

### [PortScope](https://github.com/orxanmammadov/portscope)

Shows which process is listening on a TCP port, for the moment when a dev server says “address already in use”. One binary for Windows, macOS and Linux, with JSON output and exit codes for scripts.

[Download](https://github.com/orxanmammadov/portscope/releases/latest) · Rust

### [case-delta](https://github.com/orxanmammadov/case-delta)

Compares two JUnit reports test by test. CI fails when a test starts failing, even if another one recovered and the number of failures stayed the same.

[Use it as a GitHub Action](https://github.com/orxanmammadov/case-delta#github-action) · Python

## Open source

Some of my merged changes:

| Project | What I changed |
| --- | --- |
| [node-glob](https://github.com/isaacs/node-glob/pull/676) | `hasMagic` follows the same syntax rules as glob itself |
| [minimatch](https://github.com/isaacs/minimatch/pull/363) | Brace alternatives that contain line breaks are expanded |
| [lru-cache](https://github.com/isaacs/node-lru-cache/pull/448) | Epoch timestamps survive when a cache is loaded again |
| [Ant Design](https://github.com/ant-design/ant-design/pull/60318) | Selection actions in Table and Transfer say the right thing in Azerbaijani |
| [rc-slider](https://github.com/react-component/slider/pull/1124) | Deleting a handle with the keyboard reports the completed change |
| [ng-select](https://github.com/ng-select/ng-select/pull/2942) | Search ignores case correctly in Turkish and Azerbaijani browsers |
| [Marked](https://github.com/markedjs/marked/pull/4543) | The demo preview refreshes after Clear |
| [Fluid](https://github.com/sebastienros/fluid/pull/1340) | The `handleize` filter separates words with a dash |
| [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/9970) | Filtering by language no longer cuts rows from the translation table |
| [Gookit Validate](https://github.com/gookit/validate/pull/416) | Validation messages in Turkish and Azerbaijani |

[All merged pull requests](https://github.com/search?q=is%3Apr+author%3Aorxanmammadov+is%3Amerged+-user%3Aorxanmammadov&type=pullrequests)

## Languages

JavaScript, Rust and Python in my own tools. TypeScript, C#, PHP and Go in open source work.
