# Introduction

Adding notifications to Scribe config is very easy and requires very little code to implement.
You can add as many notifications as you like to Scribe configs for each context and mode as you see fit.
The configurations applied to the Scribe configs use the same extendable config structure as normal Scribe configs.

# Adding a notifications configuration to a Scribe config

## Where to put the block

The notifications block goes at a level in the config right below the "mode" that the config corresponds to.

Add a "notifications" block which is an array.

Inside the block, the top level keys are arbitrary names. Use these names to describe what the block will do. Also, remember that using Scribes extendable configurations, you can override the contents of the blocks.

You also can set a block to null to disable it completely.

### enabled (boolean, Defaults to true)

Whether or not the block is enabled.

### notification (Notification)

This is the actual notification that will be sent. The rest of the block relates to the settings that will be set on the notification.

### settings (Optional, Array)

There currently only 1 settings you can add:

* closure (Optional, Closure) -- A closure to test if this should be sent in this via or not

### via (Array)

This block is where the via information that can automatically be used by notifications that extend GeneralNotificationAbstract can go.

#### mail (Optional, Array) Sends a notification via email and RavenGeneralNotification's, or extended classes thereof can use the settings here automatically. Note that view logic is still left to the notification class.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *to* (string) -- A email address to send too. Remember that you can use a closure here to get the email address off the entity (as can be done with all Scribe configs).
* *replyTo* (string) -- Defaults to env DEFAULT_REPLY_TO_EMAIL. The email address to reply too.
* *cc* (string[]) -- An array of people to cc the email too.
* *from* (string) -- Defaults to env DEFAULT_FROM_EMAIL. The email address the email is from.
* *priority* (number) -- A priority for the email
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a closure to key to test if the via should be sent
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification