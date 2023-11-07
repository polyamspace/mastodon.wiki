## Additional changes

### Admin features
- Add option to limit max number of uses for invites to 1 ([c626e09](https://github.com/polyamspace/mastodon/commit/c626e09c3907e0f1a0b1d1f47aadb2dcb50efc29), [47e57d0](https://github.com/polyamspace/mastodon/pull/13/commits/47e57d09c186196316f113f09150150ddfb9c991))
- Add option to disable search for logged out users ([9bcf12b](https://github.com/polyamspace/mastodon/commit/9bcf12bf10e32d41b90f6b0d64613f096f8b8fe7), [09c3650](https://github.com/polyamspace/mastodon/pull/13/commits/09c365022eb7afc80076653d0a852c1a9afcf2ac), [PR #136](https://github.com/polyamspace/mastodon/pull/136))
- Add account request text filter ([PR #2](https://github.com/polyamspace/mastodon/pull/2), [9f55560](https://github.com/polyamspace/mastodon/pull/13/commits/9f55560d7ef3ce9e6a42b95faf59bb6529f41d01))
- Add setting to customise favicon ([PR #7](https://github.com/polyamspace/mastodon/pull/7))
- Add admin user setting override ([PR #9](https://github.com/polyamspace/mastodon/pull/9))
- Add setting to overwrite publish button text ([PR #27](https://github.com/polyamspace/mastodon/pull/27))
- Add setting to allow toots with sensitive media attachments to trend ([PR #73](https://github.com/polyamspace/mastodon/pull/73))
- Add further restrictions on user created invites ([PR #137](https://github.com/polyamspace/mastodon/pull/137))
- Add ability to hide toots to moderation interface ([PR #228](https://github.com/polyamspace/mastodon/pull/228))

### Features
- Add new sounds and allow user to select notification sound ([PR #3](https://github.com/polyamspace/mastodon/pull/3))
- Add setting to disable RSS feed ([PR #11](https://github.com/polyamspace/mastodon/pull/11))
- Add syntax highlighting to code blocks ([PR #20](https://github.com/polyamspace/mastodon/pull/20))
- Add emoji reactions ([PR #21](https://github.com/polyamspace/mastodon/pull/21))
- Add alt-text modal ([PR #34](https://github.com/polyamspace/mastodon/pull/34))
- Add list of who reacted to a toot ([PR #141](https://github.com/polyamspace/mastodon/pull/141))

### UI changes

#### Frontend
- Add missing column header to about ([2c0af93](https://github.com/polyamspace/mastodon/commit/2c0af93e4e8d969861a978e8fc042b77b25faf6d))
- Rename "Publish" to "Toot" ([7357b83](https://github.com/polyamspace/mastodon/commit/7357b8379f05182bf64b6f6e420cf5a93f91820e))
- Use a different icon for threads ([891b870](https://github.com/polyamspace/mastodon/commit/891b870cec03213a561593d83afad9f77b13beb3))
- Add missing logout link to footer ([99bfd89](https://github.com/polyamspace/mastodon/commit/99bfd89dc9cc54e0c6073e449215e9ef63b84150))
- Show instance description in about when available ([0084e59](https://github.com/polyamspace/mastodon/commit/0084e592f1cb8061738d5ea81e16a1292457c163))
- Add missing column header to privacy policy ([19230fb](https://github.com/polyamspace/mastodon/commit/19230fb7d678ec1a3d4896273491c6c2e4f2ffa3))
- Replace "Get the app" with "Documentation" in footer ([b991737](https://github.com/polyamspace/mastodon/commit/b99173737d85ba5a0f881d688f8203c44646c4f1))
- Remove frontend limit of featured tags ([PR #4](https://github.com/polyamspace/mastodon/pull/4))
- Rename "post" to "toot" ([PR #23](https://github.com/polyamspace/mastodon/pull/23))
- Replace emoji picker emoji with a blobcat ([PR #24](https://github.com/polyamspace/mastodon/pull/24))
- Replace "Follow" with "Request follow" for locked accounts ([PR #26](https://github.com/polyamspace/mastodon/pull/26))
- Add timestamp to all announcements ([PR #39](https://github.com/polyamspace/mastodon/pull/39))
- Enhance domain blocks and profile directory CSS ([PR #48](https://github.com/polyamspace/mastodon/pull/48))
- Remove `contain: strict;` from empty-column-indicator ([PR #58](https://github.com/polyamspace/mastodon/pull/58))
- Fix scrolling to top in simple UI when viewing accounts ([PR #59](https://github.com/polyamspace/mastodon/pull/59), [PR #60](https://github.com/polyamspace/mastodon/pull/60))
- Add background to code blocks ([PR #67](https://github.com/polyamspace/mastodon/pull/67))
- Add "Replying to:" text to reply-indicator ([PR #77](https://github.com/polyamspace/mastodon/pull/77))
- Add toggles for "show boosts" and "show replies" to public timelines when enabled ([PR #88](https://github.com/polyamspace/mastodon/pull/88))
- Exclude threads from "Show replies" toggle ([PR #89](https://github.com/polyamspace/mastodon/pull/89))
- Add "Show threads" setting to home timeline ([PR #90](https://github.com/polyamspace/mastodon/pull/90))
- Add featured tags to profiles ([PR #103](https://github.com/polyamspace/mastodon/pull/103))
- Show first unread announcement by default ([PR #109](https://github.com/polyamspace/mastodon/pull/109))

#### Backend
- Re-add comments to invite form ([e22f6c6](https://github.com/polyamspace/mastodon/commit/e22f6c69aff4a450220e7c83b8181b7c60fbccd4), [47e57d0](https://github.com/polyamspace/mastodon/pull/13/commits/47e57d09c186196316f113f09150150ddfb9c991))
- Add styling for glitch-soc label to vanilla flavour ([PR #16](https://github.com/polyamspace/mastodon/pull/16))
- Add polyam-glitch label to some settings ([PR #74](https://github.com/polyamspace/mastodon/pull/74))
- Update custom emoji upload form ([PR #155](https://github.com/polyamspace/mastodon/pull/155))
- Add new suspended filter to domain blocks ([PR #160](https://github.com/polyamspace/mastodon/pull/160))
- Disable confirmation screen when suspending a domain ([PR #161](https://github.com/polyamspace/mastodon/pull/161))
- Do not link to remote domains in audit log for blocks ([PR #172](https://github.com/polyamspace/mastodon/pull/172))
- Add enabled/disabled filter to custom emojis ([PR #196](https://github.com/polyamspace/mastodon/pull/196))
- Link to admin domain page for domain blocks in audit log ([PR #170](https://github.com/polyamspace/mastodon/pull/170))

### Themes
- Fairy Floss ([PR #15](https://github.com/polyamspace/mastodon/pull/15))
- Oatstodon ([PR #76](https://github.com/polyamspace/mastodon/pull/76))
- Homogay ([PR #173](https://github.com/polyamspace/mastodon/pull/173))


### Misc/Fixes
- Fix Vagrantfile ([69de91a](https://github.com/polyamspace/mastodon/commit/69de91a94c3e2f19a5c55722c3cdd639a0a6fb9d))
- Remove serialisation of statuses_count ([PR #36](https://github.com/polyamspace/mastodon/pull/36))
- Add additional paths to stylelint ignoreFiles ([PR #44](https://github.com/polyamspace/mastodon/pull/44))
- Remove public access to streaming API ([PR #65](https://github.com/polyamspace/mastodon/pull/65))
- Fix scope order warning in trends RefreshScheduler ([PR #191](https://github.com/polyamspace/mastodon/pull/191))
- Use display name when adding featured tag from suggestion ([PR #211](https://github.com/polyamspace/mastodon/pull/211))
- Set `default_content_type` default from `settings.yml` ([PR #215](https://github.com/polyamspace/mastodon/pull/215))
- Fix keyboard navigation changing settings on radio buttons in local settings ([PR #216](https://github.com/polyamspace/mastodon/pull/216))
- Search in private index by default ([PR #248](https://github.com/polyamspace/mastodon/pull/248))
- Fix mentions being formatted with Markdown ([PR #253](https://github.com/polyamspace/mastodon/pull/253))
- Fix threaded mode continuously editing same toot ([PR #254](https://github.com/polyamspace/mastodon/pull/254))
- Fix editing in threaded mode adding additional local-only emoji ([PR #255](https://github.com/polyamspace/mastodon/pull/255))
- Fix collapsed toot scrolling on focus ([PR #276](https://github.com/polyamspace/mastodon/pull/276))

## Changes now included in upstream
- Fix missing link style in admin.scss ([upstream/#2007](https://github.com/glitch-soc/mastodon/pull/2007), originally [3675b0b](https://github.com/polyamspace/mastodon/commit/3675b0b21612441c6dfc33265c44b7059b319f44))
- Fix being unable to react to announcements with keycap number sign emoji ([upstream #2004](https://github.com/glitch-soc/mastodon/pull/2004), originally [PR #17](https://github.com/polyamspace/mastodon/pull/17))
- Fix Lint Code Base from failing ([upstream/#2066](https://github.com/glitch-soc/mastodon/pull/2066), originally [4883cec](https://github.com/polyamspace/mastodon/commit/4883ceca81d5b7909e196727ce75c29fb1c5038f), [bdea73c](https://github.com/polyamspace/mastodon/commit/bdea73c2eea74b704583859b27c7438db5739ac6), [8b98ff3](https://github.com/polyamspace/mastodon/commit/8b98ff35f6eb983bc2f89156b2c33179cbb57449))
- Fix admin trends using wrong serializer ([upstream/#2087](https://github.com/glitch-soc/mastodon/pull/2087), originally [PR #40](https://github.com/polyamspace/mastodon/pull/40))
- Add page for followed hashtags ([upstream/#2087](https://github.com/glitch-soc/mastodon/pull/2087), originally [PR #6](https://github.com/polyamspace/mastodon/pull/6))
- Add option to make landing page /about ([upstream/#2087](https://github.com/glitch-soc/mastodon/pull/2087), originally [25131ba](https://github.com/polyamspace/mastodon/commit/25131baa59caad3976378a91278b6ba30c685274), [526d437](https://github.com/polyamspace/mastodon/pull/13/commits/526d437af2adda52d55701123b4f2e52aa007516))
- Add dropdown menu item to open admin interface for remote domains ([upstream/#2071](https://github.com/glitch-soc/mastodon/pull/2071), originally [PR #8](https://github.com/polyamspace/mastodon/pull/8))
- Add role badges to web interface ([upstream/#2096](https://github.com/glitch-soc/mastodon/pull/2096), originally [543301a](https://github.com/polyamspace/mastodon/commit/543301a5c09485f91a1ef976f5404182dd2d2354), [d86bef9](https://github.com/polyamspace/mastodon/commit/d86bef912d3a9e76ce79ed5778d83ad60780bcc0), [9edeb60](https://github.com/polyamspace/mastodon/commit/9edeb6087908e21a257854a7424c5e58148e4323))
- Fix most lint issues ([upstream/#2119](https://github.com/glitch-soc/mastodon/pull/2119), originally [PR #10](https://github.com/polyamspace/mastodon/pull/10), [PR #22](https://github.com/polyamspace/mastodon/pull/22), [PR #49](https://github.com/polyamspace/mastodon/pull/49))
- Add exclusive lists ([upstream/#2246](https://github.com/glitch-soc/mastodon/pull/2246), originally [PR #1](https://github.com/polyamspace/mastodon/pull/1), [PR #51](https://github.com/polyamspace/mastodon/pull/51))
- Reset language to default when cancelling a reply ([upstream/#2114](https://github.com/glitch-soc/mastodon/pull/2114), originally [PR #61](https://github.com/polyamspace/mastodon/pull/61))
- Add visual indicator that image has alt text ([upstream/#2215](https://github.com/glitch-soc/mastodon/pull/2215), originally [PR #5](https://github.com/polyamspace/mastodon/pull/5))
- Fix public timeline not indicating new toots when `onlyRemote` or `allowLocalOnly` is enabled ([upstream/#2336](https://github.com/glitch-soc/mastodon/pull/2336), originally [PR #193](https://github.com/polyamspace/mastodon/pull/193))