# TinyWiki is as it sounds a tiny wiki.

The program is written for nodejs.
But its more like a code base for node applications needing a web interface than a regular wiki.
Whats often is lacking in applications is the possibility to add help and documentation on demand.
TinyWiki is built just for that.
The editor is pure HTML and has a number of often used tags insert able by buttons.
The button will add an internal link from a selected text. When page is Published its just to click on the link to enter the new subject.
Internal links will be colorized to mark if they exists or not.

## Install

After unpacking you will need to add websocket packet.
Its just to run _npm install_ in the downloaded directory and you should be ready to launch.
Then you probably want to change the value after "pass" in package.json to an own password.
You may also want to add a user used for login.
Or change the default listen port by adding a "port":"newport" value.
start with _npm start_

## Before changing code

Under installation the directory _node_modules_ was added. Add this to .gitignore to avoid putting it under git control.

## How TinyWiki works

When browsing a topic (default is _main_) the topic will be fetched from _wickipages_ and processed to add classes for EXSIST or NONE on links.
The CSS is added by the tinywiki.js on page.
When you have created or changed a page those tags will be removed before the page is sent by websocket to the server and stored in _wickipages_ folder by wshandler.js .
