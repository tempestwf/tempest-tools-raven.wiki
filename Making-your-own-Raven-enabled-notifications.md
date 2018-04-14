# Introduction

If you extend GeneralNotificationAbstract for your notification, then most of the work of building a notification is done for you.

These notifications will take all their via information from the Raven sections of the config in your Scribe entity configs.

You still, however, will likely need to add view logic for your notifications (such as the text content of your emails).

These kinds of notifications provide several methods you can extend in your class to easily add view logic to each of the notifications.

Additionally, you can override any other methods you like in the class to provide your own, more traditional (or less so) Laravel notification functionality as needed.

# Methods you can override to add view logic to the notification.

The following methods may be overridden to add your own view logic. All you need to do is modify the object passed in the first argument to each method in order to add your own view logic (or do anything else you want with the notification as well).

```
/**
     * A method to be overridden add additional stuff to a mail message (such as the sort of things that generally be handled by a view).
     *
     * @param MailMessage $mailMessage
     * @param EntityContract $notifiable
     * @param array $settings
     * @return MailMessage
     */
    protected function addToMailMessage(MailMessage $mailMessage, EntityContract $notifiable, array $settings):MailMessage {
        return $mailMessage;
    }

    /**
     * A method to be overridden add additional stuff to a nexmo message (such as the sort of things that generally be handled by a view).
     *
     * @param NexmoMessage $nexmoMessage
     * @param EntityContract $notifiable
     * @param array $settings
     * @return NexmoMessage
     */
    protected function addToNexmoMessage(NexmoMessage $nexmoMessage, EntityContract $notifiable, array $settings):NexmoMessage {
        return $nexmoMessage;
    }

    /**
     * A method to be overridden add additional stuff to a slack message (such as the sort of things that generally be handled by a view).
     *
     * @param SlackMessage $slackMessage
     * @param EntityContract $notifiable
     * @param array $settings
     * @return SlackMessage
     */
    protected function addToSlackMessage(SlackMessage $slackMessage, EntityContract $notifiable, array $settings):SlackMessage {
        return $slackMessage;
    }
```

