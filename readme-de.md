# Contact 1.0.9

Kontaktformular zum Versenden von E-Mails. Erweiterung für Yellow. Entwickelt von Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Bildschirmfoto" /></p>

## Wie man eine Erweiterung installiert

[ZIP-Datei herunterladen](https://github.com/annaesvensson/yellow-contact/archive/refs/heads/main.zip) und in dein `system/extensions`-Verzeichnis kopieren. [Weitere Informationen zu Erweiterungen](https://github.com/annaesvensson/yellow-update/tree/main/readme-de.md).

## Wie man ein Kontaktformular benutzt

Das Kontaktformular ist auf deiner Webseite vorhanden als `http://website/contact/`. In der Regel werden Nachrichten die im Kontaktformular eingegeben werden an den Webmaster gesendet. Die E-Mail des Webmasters wird in den [Systemeinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-system) in der Datei `system/extensions/yellow-system.ini` festgelegt. Ganz oben auf einer Seite kannst du einen anderen `Author` und `Email` in den [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) festlegen.

## Wie man ein Kontaktformular beschränkt

Falls du nicht willst dass Nachrichten an beliebige Kontaktpersonen gesendet werden, beschränke das Kontaktformular. Öffne die Datei `system/extensions/yellow-system.ini` und ändere `ContactFormRestriction: 1`. Alle Nachrichten gehen dann direkt an den Webmaster und es ist nicht mehr möglich eine andere E-Mail in den [Seiteneinstellungen](https://github.com/annaesvensson/yellow-core/tree/main/readme-de.md#einstellungen-seite) ganz oben auf einer Seite festzulegen.

## Wie man ein Kontaktformular vor Werbung schützt

Du kannst dein Kontaktformular vor Werbung, Spam und unerwünschten Nachrichten schützen. Die wichtigsten Schutzmechanismen sind standardmäßig aktiviert. Weitere Schutzmechanismen lassen sich bei Bedarf aktivieren. Öffne die Datei `system/extensions/yellow-system.ini` und ändere `ContactLinkProtection: 1`. Nachrichten dürfen dann keine anklickbaren Links mehr enthalten, das blockiert viele unerwünschte Nachrichten, aber lässt normale Nachrichten durch. Du kannst ausserdem Stichwörter im Spamfilter einstellen, netterweise schicken viele Spammer die selbe Nachricht mehrfach. Für eigene Schutzmechanismen gibt es eine [API für Entwickler und Designer](https://github.com/annaesvensson/yellow-maintain/blob/main/yellow-api-for-developers-and-designers.md).

## Beispiele

Inhaltsdatei fürs Kontaktformular

    ---
    Title: Kontaktiere einen Menschen
    TitleSlug: Contact
    Layout: contact
    Status: unlisted
    --- 

Inhaltsdatei fürs Kontaktformular mit einer anderen Kontaktperson:

    ---
    Title: Kontaktiere einen Menschen
    TitleSlug: Contact
    Layout: contact
    Status: unlisted
    Author: Anna Svensson
    Email: anna@svensson.com
    ---

Inhaltsdatei mit Link zum Kontaktformular:

    ---
    Title: Beispielseite
    ---    
    Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut 
    labore et dolore magna pizza. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
    nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit 
    esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt 
    in culpa qui officia deserunt mollit anim id est laborum.
    
    [Kontaktiere einen Menschen](/contact/).

Verschiedene Spamfilter in den Systemeinstellungen festlegen:

    ContactSpamFilter: advert|promot|market|click here
    ContactSpamFilter: advert|buy|tokens|likes|followers|subscribers
    ContactSpamFilter: werbung|intelligenz|suchmaschine|optimierung

Erweiterungsdatei für eigenen Schutzmechanismus:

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

## Einstellungen

Die folgenden Einstellungen können in der Datei `system/extensions/yellow-system.ini` vorgenommen werden:

`Author` = Name des Webmasters  
`Email` = E-Mail des Webmasters  
`From` = E-Mail für ausgehende Nachrichten  
`ContactMailDailyLimit` = Anzahl der erlaubten E-Mail-Zustellungen pro Tag, 0 für unbegrenzt  
`ContactFormRestriction` = Kontaktformularbeschränkung aktivieren, 1 oder 0  
`ContactLinkProtection` = Schutz vor anklickbaren Links aktivieren, 1 oder 0  
`ContactTimerProtection` = Schutz vor schnellem Absenden aktivieren, 1 oder 0  
`ContactBotProtection` = Schutz vor schlechten Bots aktivieren, 1 oder 0  
`ContactSpamFilter` = Spamfilter als regulärer Ausdruck, `none` um zu deaktivieren  

Die folgenden Dateien können angepasst werden:

`system/layouts/contact.html` = Layoutdatei für Kontaktseite  
