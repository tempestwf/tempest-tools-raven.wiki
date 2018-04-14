# Introduction

Adding notifications to Scribe entity configs is easy and requires very little code to implement.
You can add as many notifications as you like to Scribe configs for each context and mode as you see fit.
The configurations applied to the Scribe configs use the same extendable config structure as normal Scribe configs.
Please see the Scribe documentation for more details on these configuration concepts:

[tempest-tools-scribe/wiki](https://github.com/tempestwf/tempest-tools-scribe/wiki)

# Adding capabilities to an entity

In order to add Raven's functionality to an entity, you need to add a trait and an interface to the entity.

```
implements NotifiableEntityContract
```

```
use NotifiableTrait
```

# Adding a notifications configuration to a Scribe config

## Where to put the block

The notifications block goes at a level in the config right below the "mode" that the config corresponds to.

Add a "notifications" array block to each mode, in each context as you see fit, remembering also that like all Scribe configs the attributes you add can be inherited by other parts of the config.

Inside the block, the top level keys are arbitrary names. Use these names to describe what the block will do. Also, remember that using Scribes extendable configurations, you can override the contents of the blocks when you inherit from them. In other words, the keys provide an easy way to override blocks of functionality when implementing inheritance from them.

You also can set the value of a block to null to disable it completely while using inheritance.

## Additional considerations

Remember that it is recommended that you use ArrayExpressions in the place of closures (where applicable), though closures will work too. To be clear, the documentation below lists closures, but they can be replaced with closures housed in the appropriate [ArrayExpressions](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayExpressions).

Additional, remember that since you are using Scribe configs, anywhere you would normally put a static value, you can put in a closure or an array expression instead. Closures or ArrayExpressions housing closures will need to return a value of the type specified in the documentation. 

### enabled (boolean, Defaults to true)

Whether or not the block is enabled.

### notification (Notification)

This is the actual notification object that will be sent. The rest of the block relates to the settings that will be set on the notification. Remember that you are instantiating a notification here, and if you are using a Raven generic notification or an object from a class that extends it, you should also pass it to the current Entity. Like so:

```
new EmailVerificationNotification($this)
```

### settings (Optional, Array)

There currently only 1 settings you can add:

* closure (Optional, Closure) -- A closure to test if this should be sent or not. Return false from the closure to prevent the notification being sent.

### via (Array)

This block is where the via information that can automatically be used by notifications that extend GeneralNotificationAbstract can go.

#### mail (Optional, Array) 

Sends a notification via email and RavenGeneralNotification's, or extended classes thereof. Note that view logic still will need to be implemented in the notification class.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *to* (string) -- A email address to send too. Remember that you can use a closure here to get the email address off the entity (as can be done with all Scribe configs). You also could get or compose the address any way you like inside the logic of the closure.
* *replyTo* (string) -- Defaults to env DEFAULT_REPLY_TO_EMAIL. The email address to reply too.
* *cc* (string[]) -- An array of people to cc the email too.
* *from* (string) -- Defaults to env DEFAULT_FROM_EMAIL. The email address the email is from.
* *priority* (number) -- A priority for the email
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a "closure" key with a closure as a value to test if the via should be sent.
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification. There is no built-in handling of these options, these are for you to build your own functionality around.

#### nexmo (Optional, Array) 

Sends a notification via nexmo through RavenGeneralNotification's, or extended classes thereof. Note that view logic still will need to be implemented in the notification class.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *from* (string) -- Defaults to env DEFAULT_FROM_PHONE. A number to send the text message from.
* *to* (string) -- A number to send the text message to. Remember that you can use a closure here to get the phone number off the entity (as can be done with all Scribe configs). You also could get or compose the number any way you like inside the logic of the closure.
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a "closure" key with a closure as a value to test if the via should be sent.
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification. There is no built-in handling of these options, these are for you to build your own functionality around.

#### slack (Optional, Array) 

Sends a notification via slack and RavenGeneralNotification's, or extended classes thereof. Note that view logic still will need to be implemented in the notification class.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *from* (string) -- Defaults to env DEFAULT_FROM_SLACK. A slack user to send from
* *to* (string) -- channel to send to. Remember that you can use a closure here to get the slack user off the entity (as can be done with all Scribe configs). You also could get or compose the slack user any way you like inside the logic of the closure.
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a "closure" key with a closure as a value to test if the via should be sent.
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification. There is no built-in handling of these options, these are for you to build your own functionality around.

#### DoctrineChannel::class|database (Optional, Array) 

Additional methods of sending notifications which Raven has no additional options for.

Laravel Doctrine is used for DoctrineChannel.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a "closure" key with a closure as a value to test if the via should be sent.
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification. There is no built-in handling of these options, these are for you to build your own functionality around.

#### broadcast (Optional, Array) 

Sends notification as a broadcast. Please note that unlike default notifications these send to a channel with a name generated by: preg_replace('/\/', '.', \get_class($this->getEntity())) . '.' . $this->getEntity()->getId();. This for example might look like App.API.V1.Entities.{userId}. Entities toArray functionality provided by Scribe will be automatically used for the contents of the broadcast. You can override this functionality with in the Notification class as you see fit.

* *enabled* (boolean) -- Defaults to true. This is whether or not the via is enabled.
* *channel* (string) --  A channel to send the notification on. Works with Laravel 5.6. Remember that you can use a closure here to compose the channel any way you like inside the logic of the closure.
* *settings* (array) -- Optional. Can be null to disable the block. Can contain a "closure" key with a closure as a value to test if the via should be sent.
* *options* (array) -- Optional. Any additional user options you would like to have passed to your notification. There is no built-in handling of these options, these are for you to build your own functionality around.

# Full example of config as code

```
// The following block would be put at the level just below the mode in a scribe config for the entity
$config = [
    'notifications'=>[ // A list of arbitrary key names with the actual notifications information that will be sent
        '<string>'=> [ // Make null to disable this notification
            'enabled'=>'<boolean|null>', // Defaults to true. This is where or not notifications are enabled for this context and mode.
            'notification'=>'<Notification>', // A notification to send. If you use a notification that extends RavenGeneralNotification the rest of the functionality that can be set in this config will be used
            'settings'=>[ // Optional. Can be null to disable the block.
                'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
            ],
            'via'=>[ // A key name for the type of notification, such as: mail, nexmo, etc. A value of an array with additional properties.
                'mail'=>[ // Optional. Sends a notification via email and RavenGeneralNotification's, or extended classes there of can use the settings here automatically. Note that view logic is still left to the notification class
                    'enabled'=>'<boolean|null>', // Defaults to true. This is whether or not the via is enabled.
                    'to'=>'<string|null>', // A email address to send too. Remember that you can use a closure here to get the email address off the entity (as can be done with all Scribe configs).
                    'replyTo'=>'<string|null>', // Defaults to env DEFAULT_REPLY_TO_EMAIL. The email address to reply too.
                    'cc'=>'<string[]|null>', // An array of people to cc the email too.
                    'from'=>'<string|null>', // Defaults to env DEFAULT_FROM_EMAIL. The email address the email is from.
                    'priority'=>'<number|null>',// A priority for the email
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
                    ],
                    'options'=>'<array|null>' // Optional. Any additional user options you would like to have passed to your notification
                ],
                'nexmo'=>[ // Optional. Sends notifications via nexmo. Note that view logic is still isolated to the notification class
                    'enabled'=>'<boolean|null>', // Defaults to true. This is whether or not the via is enabled.
                    'from'=>'<string|null>', // Defaults to env DEFAULT_FROM_PHONE. A number to send the text message from.
                    'to'=>'<string|null>', // A number to send the text message to.
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
                    ],
                    'options'=>'<array|null>' // Any additional user options you would like to have passed to your notification
                ],
                'slack'=>[ // Optional. Sends notifications via slack.
                    'enabled'=>'<boolean|null>', // Defaults to true. This is whether or not the via is enabled.
                    'from'=>'<string|null>', // Defaults to env DEFAULT_FROM_SLACK. A slack user to send from
                    'to'=>'<string|null>', // channel to send to
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
                    ],
                ],
                '<DoctrineChannel::class|database>'=>[ // Optional. Additional methods of sending notifications which Raven has no additional options for
                    'enabled'=>'<boolean|null>', // Defaults to true. This is whether or not the via is enabled.
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
                    ],
                    'options'=>'<array|null>' // Optional. Any additional user options you would like to have passed to your notification
                ],
                'broadcast'=>[ // Optional. Sends notification as a broadcast. Please note that unlike default notifications these send to channel channel with a name generated by: preg_replace('/\/', '.', \get_class($this->getEntity())) . '.' . $this->getEntity()->getId();. This for example might look like App.API.V1.Entities.{userId}.  Entities toArray functionality provided by Scribe will be automatically used for the contents of the broadcast.
                    'enabled'=>'<boolean|null>', // Defaults to true. This is whether or not the via is enabled.
                    'channel'=>'<string|null>', // A channel to send the notification on. Works with Laravel 5.6
                    'settings'=>[ // Optional. Can be null to disable the block.
                        'closure'=>'<closure|null>', // Optional. A closure to test if this should be sent in this via or not
                    ],
                    'options'=>'<array|null>' // Optional. Any additional user options you would like to have passed to your notification
                ]
            ]
        ]
    ],
];
```

# Simple working example

```
'notifications'=>[ // A list of arbitrary key names with the actual notifications that will be sent
	'emailVerification'=>[
		'notification'=>new EmailVerificationNotification($this),
		'via'=>[
			'mail'=>[
				'to'=>ArrayExpressionBuilder::closure(function () {
					return $this->getEmail();
				})
			]
		]
	]
]
```