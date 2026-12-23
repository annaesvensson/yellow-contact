# Contact 1.0.9

Contact form for sending emails. Extension for Yellow. Developed by Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Screenshot" /></p>

## How to install an extension

[Download ZIP file](https://github.com/annaesvensson/yellow-contact/archive/refs/heads/main.zip) and copy it into your `system/extensions` folder. [Learn more about extensions](https://github.com/annaesvensson/yellow-update).

## How to use a contact form

The contact form is available on your website as `http://website/contact/`. Usually messages entered in the contact form are sent to the webmaster. The webmaster's email is defined in the [system settings](https://github.com/annaesvensson/yellow-core#settings-system) in file `system/extensions/yellow-system.ini`. You can set a different `Author` and `Email` in the [page settings](https://github.com/annaesvensson/yellow-core#settings-page) at the top of a page.

## How to restrict a contact form

If you don't want that messages are sent to any contact person, then restrict the contact form. Open file `system/extensions/yellow-system.ini` and change `ContactFormRestriction: 1`. All messages go directly to the webmaster and it's no longer possible to set a different email in the [page settings](https://github.com/annaesvensson/yellow-core#settings-page) at the top of a page.

## How to protect a contact form from advertising

You can protect your contact form from advertising, spam and unwanted messages. The most important protection mechanisms are activated by default. Further protection mechanisms can be activated if necessary. Open file `system/extensions/yellow-system.ini` and change `ContactLinkProtection: 1`. Messages must then no longer contain clickable links, this blocks many unwanted messages, but allows normal messages to pass through. You can also configure keywords in the spam filter, fortunately, many spammers send the same message multiple times. For custom protection mechanisms there's an [API for developers and designers](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Examples

Content file for contact form:

    ---
    Title: Contact a human
    TitleSlug: Contact
    Layout: contact
    Status: unlisted
    --- 

Content file for contact form with a different contact person:

    ---
    Title: Contact a human
    TitleSlug: Contact
    Layout: contact
    Status: unlisted
    Author: Anna Svensson
    Email: anna@svensson.com
    ---

Content file with link to contact form:

    ---
    Title: Example page
    ---
    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.

    [Contact a human](/contact/).

Configuring different spam filters in the system settings:

    ContactSpamFilter: advert|promot|market|click here
    ContactSpamFilter: advert|buy|tokens|likes|followers|subscribers
    ContactSpamFilter: advert|intelligence|search engine|optimisation

Extension file for custom protection mechanism:

```
<?php
// Example extension, https://github.com/annaesvenson/yellow-example

class YellowExample {
    const VERSION = "1.0.5";
    public $yellow;         // access to API
    
    // Handle initialisation
    public function onLoad($yellow) {
        $this->yellow = $yellow;
    }
    
    // Handle validation
    public function onValidate($action, $data) {
        $status = null;
        if ($action=="contact" && $data["senderEmail"]=="spam@montypython.com") {
            $status = "spam";
        }
        return $status;
    }
}
```

## Settings

The following settings can be configured in file `system/extensions/yellow-system.ini`:

`Author` = name of the webmaster  
`Email` = email of the webmaster  
`From` = email for outgoing messages  
`ContactMailDailyLimit` = number of email deliveries allowed per day, 0 for unlimited  
`ContactFormRestriction` = enable contact form restriction, 1 or 0  
`ContactLinkProtection` = enable protection against clickable links, 1 or 0  
`ContactTimerProtection` = enable protection against sending quickly, 1 or 0  
`ContactBotProtection` = enable protection against bad bots, 1 or 0  
`ContactSpamFilter` = spam filter as regular expression, `none` to disable  

The following files can be customised:

`system/layouts/contact.html` = layout file for contact page  
