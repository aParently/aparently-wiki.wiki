## Authentication
`/v2/pusher/auth` (see [pusher docs](https://pusher.com/docs/authenticating_users#/lang=ios) re: specifying auth callback url)

## Channels

See [pusher docs](https://pusher.com/docs/client_api_guide/client_channels) for information about different channel types. The presence channel contains data about the occupancy which can be used to check online status for users.

## Personal Channel
  
### `private-:parent_id`
Provides user's app/site-wide pushes. The value `:parent_id` is the `id` of the currently logged in user. Subscribe on login. Unsubscribe on logout.
  
#### Personal Channel Events
**`notifications-update` => `{"unread_count": 1, "notification_id": 293}`**

> This event is fired any time a new notification is created or an unread notification is marked as read. `"notification_id"` can be null.


**`joined-group` => `{"id": 1}`**

> Fired any time the user joins a group. Response data includes the id of the joined group.


**`left-group` => `{"id": 1}`**

> Fired any time the user leaves (or is removed from) a group. Response data includes the id of the joined group.


**`mention-me`** **`assigned-me`** **`commented-on`**

> Can be ignored.

## Feed Channel

### `presence-:feed_type-:feed_id`
Channel for news feeds. For example, a Group feed channel name would be `"presence-group-1"`. Subscribe when viewing the news feed. Unsubscribe when not viewing the news feed.

#### Feed Channel Events

**`new-feed-item`** => `{id: 1, item_id: 1, item_type: "post", feed_type: "group"}`

> A new feed item has been to the feed.


## Comment Channel

### `private-:commentable_type-:commentable_id`
This is the channel format for objects that can be commented on. For example, an Event comment channel would be named `private-event-1`, and a FeedItem channel would be `private-feeditem-1`.

Join this channel when viewing a commentable object. Leave the channel when no longer viewing that object.

#### Comment Channel Events

**`new-comment`** => `{id: comment.id}`

> A new comment has been added. The response object includes the ID of the comment.


**`updated-comment`** => `{id: comment.id}`

> A new comment has been updated. The response object includes the ID of the comment.