## Exclusive Lists
Exclusive lists are list that exclude users on that list from the home timeline.
So if you follow some bots or a lot of users, you can add them to an exclusive list and keep your timeline clean.
To convert a regular list to an exclusive list, open the column settings and activate "Hide users on this list from home timeline"
![Screenshot_2023-03-22_19-01-29](https://user-images.githubusercontent.com/117664621/226996556-ce4717b5-7e70-4dae-9aa0-589dae3dbe79.png)

This feature was introduced in [PR #1](https://github.com/polyamspace/mastodon/pull/1)

## User Selectable Notification Sound
Users can select which notification sound plays when receiving a notification.
The setting can be found in Preferences > Notifications

Admins can add additional sounds:
- Add sound file to `/public/sounds`
- Add sound to `/config/sounds.yml`
- (Optional) Add a label to `/config/locales-glitch/en.yml`

This feature was introduced in [PR #3](https://github.com/polyamspace/mastodon/pull/3)

## Disable RSS Feed
Users can deactivate the automatic RSS feed generated for their public toots by checking the "Disable RSS feed for your public toots" in Preferences > Other

This feature was introduced in [PR #11](https://github.com/polyamspace/mastodon/pull/11)

## Syntax Highlighting
When using Markdown to create codeblocks users can set a language by appending it to the opening \```

![Screenshot_2023-03-02_20-30-18](https://user-images.githubusercontent.com/117664621/227000031-a89175c7-3e8b-41ad-b577-b9d8a1e2bd4f.png)

This feature was introduced in [PR #20](https://github.com/polyamspace/mastodon/pull/20)

## Emoji Reactions
Users can react to toots with emojis.
This also includes custom emojis.

This feature was introduced in [PR #21](https://github.com/polyamspace/mastodon/pull/21)

## Alt-text Modal
By clicking the `alt` label on media attachments, users can open a modal which shows the alt-text of the attachment.

![Screenshot_2023-01-09_03-11-03](https://user-images.githubusercontent.com/117664621/227001531-2a10ca2e-d63e-428b-9362-0943f4ad4d40.png)

This feature was introduced in [PR #34](https://github.com/polyamspace/mastodon/pull/34)