# <b>Welcome to the Mail-Server-Scripts wiki !</b>
We are including Mail Server installation, configuration, etc scripts, & links to the actual author site for original codes.<br />
We are also including modified scripts to use known (mail server) projects, to increase/unlock few essential+basic features to increase security & privacy, & basic essential functionalities.<br />
<br /><br />

Abbreviations/abbr<b>:</b> <b class="b">•</b> adv = advanced <b class="b">•</b> aka = also-known-as <b class="b">•</b> i.e = in-example <b class="b">•</b> e.g = example-goes
<br /><br />

What is a Mail-Server ? various category/type of software performs various functions/steps/process in order to create, transfer, send, receive, obtain, view emails from one email address into another<b>.</b> A mail server contains multiple type of software, and usually functioning in middle of those pre-mentioned email handling process/steps : receives an outbound email from sender user, sends email into another mail-server, and a mail server also receives an email from another mail server, & stores/holds it in a mailbox for later access by mail-user<b>.</b> A <a href="https://en.wikipedia.org/wiki/Message_transfer_agent">MTA</a>(mail-transfer-agent) is a type/category of software/tool that can send (and receive) emails from one mail-server into (or from) another mail-server, so MTA is a part of mail-server packages, i.e: Postfix, etc<b>.</b> As MTA performs the core-function of sending/receiving the email, often all mail-server components are combinedly & erroneously called just "MTA" ! instead of correctly calling it "mail-server package"<b>.</b> A <a href="https://en.wikipedia.org/wiki/Mail_submission_agent">MSA</a>(message/mail-submission-agent) is a type of software that receives email from user, user's outgoing emails, MSA then gives that email to MTA to send it out, MSA is usually part of mail-server packages<b>.</b> A <a href="https://en.wikipedia.org/wiki/Mail_user_agent">MUA</a>(mail-user-agent) is a type of software that can create/compose an email, submits new emails into the MSA type of software to send the email out, MUA can also obtain received emails from MDA type of software to show/display it to user, i.e: Thunderbird, etc, MUA is not part of mail-server packages, MUA is aka "email-client"<b>.</b> A <a href="https://en.wikipedia.org/wiki/Mail_delivery_agent">MDA</a>(mail/message-delivery-agent, it is aka: LDA) is a type of software that holds received emails in user's mailbox, and MDA allows MUA to obtain received emails, and MDA gets email after MTA receives email from (remote or it-self) mail-server, and MDA is a part of mail-server packages, e.g: dovecot, etc<b>.</b> Besides those basic functions : a mail-server often needs to scan for malware & remove it from emails or quarantine the infected email , mail-server also needs to find-out the trustworthiness of email sender's server or domain by checking (a domain/server's) reputation scores, to stop spammers/abusers/exploiters, etc.
<br /><br />

<b>PROJECT GOALS/OBJECTIVES:</b><br />
So our (this "<b>Mail-Server-Scripts</b>" project) <b>objective</b> is to <b>modify+improve these<b>(mentioned in below) <b>known projects/scripts to ENABLE essential security related & necessary advanced features & configurations</b> to allow mail-server owners & users to "<b>really enjoy</b>" a "<b>free</b>" edition or <b>open-source</b> based edition for <b>free</b> to send/receive emails & communicate with peace, now that is very clear statement & simple, and not-deceptive<b>:</b><dl>
<dd>iRedMail Open-Source-Edition (aka: iRedMail-OSE, iRM-OSE) (aka free-edition) & iRedAdmin-OSE/free-edition.<br />
</dd></dl>
Our <b>OBJECTIVE</b> is also to NOT-enable ALL PRO/PAID/ADVANCED FEATURES into a "free-edition", but ONLY those, which are essential for personal/private/team PRIVACY, SECURITY, etc<b>.</b>  &#160;Mail server operator / admin who wants to use open-source mail-server (i.e: iRedMail, Mail-in-a-Box, etc) for medium to large scale commercial/office/retail-store etc based BIG-business/corporation/LLC/group, etc then such admin/operator/person need+should use professionally supported open-source mail-server options (i.e: iRedMail-Pro, Mail-in-a-Box, etc, etc too many list all of them here)  &#160;Or such operator/person can also choose & use any other <b>open-source & FREE SCRIPTS that allow to configure all mail-server related open-source tools/software for creating full mail-server for free</b>, which we will also include/support in this Wiki sub-site, as part of this project<b>.</b><br />
We will support advanced feature requirements/need of : <b>very-SMALL-SCALE business</b>/group, or single-individual personal, or <b>sole-proprietorship</b> very-small <b>business</b>, or two individual-person (a very small-<b>group</b>) based <b>business</b>/personal, or (human)-<b>family</b> personal/business, or <b>home-business</b> or <b>home-office</b> , etc<br />
as everyone need to work/earn for their MINIMAL <b>survival</b> and everyone needs to contribute/share their skills with others, and everyone has fundamental <b>Rights</b> for securely/privately communicate & share-information with others<b>.</b>
<br /><br />

We need to help each other, so please contribute/participate, Thank you in advance.
<br /><br />
<br />


<b>MANAGE DATABASE</b> MySQL/MariaDB/PostgreSQL,etc database easily<b>:</b><br />
<a href="https://sourceforge.net/projects/phpmyadmin/">phpMyAdmin</a> : MySQL, MariaDB.<br />
<a href="https://sourceforge.net/projects/pgweb.mirror/">pgWeb</a> : PostgreSQL.<br />
<br />

<b>MANAGE MTA</b>, etc<b>:</b><br />
<a href="https://sourceforge.net/projects/postfixadmin/">Postfix-Admin</a> : Postfix.<br />
<br />

<b>WEBMAIL:</b><br />
<a href="https://sourceforge.net/projects/roundcubemail/">Roundcube Webmail</a>: Roundcube.<br />
<br />

<b>MANAGE SERVER:</b><br />
<a href="https://sourceforge.net/projects/webadmin/">Webmin</a> <sup><a href="https://github.com/webmin/webmin">g</a></sup> : a web-based system administration tool for Unix/Linux servers and services.<br />
<br />

<b>MAIL SERVER PACKAGES</b> (script to integrate open-source tools/software & turn into mail server)<b>:</b><dl>
<dd><a href="https://sourceforge.net/projects/courier/">Courier Mail Server</a> mail-server package : it is an integrated mail/groupware server based on open commodity protocols such as ESMTP, IMAP, POP3, LDAP, SSL, and HTTP. It provides ESMTP, IMAP, POP3, Webmail, calendaring, and mailing list services.</dd>
<dd><b><a href="https://github.com/iredmail/iRedMail">iRedMail</a></b>+<b><a href="https://github.com/iredmail/iRedAdmin">iRedAdmin</a></b> mail server package <b>:</b> 
<b>DEVS HAVE DISABLED ALMOST-ALL FEATURES & CONFIGURATIONS in free-edition</b>, except around only four features of iRedMail-Pro & iRedAdmin-Pro (paid) edition, that are allowed to be configured through iRedAdmin-OSE / free-edition-panel ! And, still appears to be deceptively using the words "free" & "full-featured" & "mail-server", etc either in same sentence !!! Or in different sentences that are next to each other or one-after-the-other ! 
Another major issue is, iRedMail allows mail-server admin to download an **initial email** which contains config-info all passwords for all (initial) accounts, passwords of all databases, etc over (self-signed 2048bit-RSA based) very-<b>weakly</b>-encrypted IMAP/143/IMAPS/993 or POP3/110/POP3S/995 connection, which is opposite of good-or-best security practice ( which this project-devs are claiming that they are using ! ) , and **iRedMail installer does not show those config-info directly to the server admin (immediately) after the (iRedMail) installation!**, or does not show config-info in that initial email over webmail based HTTPS/443 securely connected webpage (but initially webmail is also weakly-encrypted, as its using that 2048bit-RSA self-signed cert). As this initial-mail (config-info email) with private-info has traveled thru weakly-encrypted connection, all passwords in it are easily recoverable & not-private to whoever stored/cached/decrypted/viewed it.<br />
OSE = Open Source Edition.<ul>
<li> OSE / FREE-EDITION (iRedMail-OSE + iRedAdmin-OSE) features <b>:</b> (1) Only one/single admin user is allowed to manage all mail-user's & all domain's basic config, (2) admin panel can show multiple language based localized web interface, (3) option to manage unlimited number of mail domains, (4) limited set of options to create+configure unlimited number of mail users<b>.</b></li>
<li> PRO / PAID-EDITION (iRedMail-OSE + iRedAdmin-Pro) features <b>:</b> (1) RESTful API Interface, (2) Unlimited Mailing List/Aliases, (3) Unlimited Separated Domain Admin, (4) Advanced Domain Management (Relay, Backup MX, etc), (5) Advanced User Management (Per-user Relay, Mail forwarding, etc), (6) Self-Service (allows mail server end-user to manage Password, Mail Forwarding, Whitelists, Blacklists, Spam Policy, etc), (7) Service Control (enable/disable POP3, IMAP, SMTP, <a href="https://en.wikipedia.org/wiki/Sieve_%28mail_filtering_language%29)">Sieve filter</a>, Mail Forwarding, BCC, etc), (8) Spam/Virus Quarantining, View info (size, spam score, etc), (9) Throttling, (10) Whitelisting & Blacklisting (based on IP adrs/net, sender adrs, sender domain-name), (11) Searching Account, (12) Log Maildir Path of Deleted Dail User, (13) Log Admin Activities, (14) Fail2ban Integration (view banned IP adrs, Country/City, RDNS, log lines which triggered the ban, & unban when necessary), (15) Last login track (time, etc)<b>.</b>
</li>
</ul>
</dd>
</dl>
<br />


<br /><br />
<br /><br />
<a name="License"></a>
<div width="100%"><b>Mail-Server-Scripts:</b><br />
 All Script(s)/Tool(s), Config(s)/Settings, etc For “Mail-Server-Scripts” (this project)
 are <b>Released with following four COMBINED LICENSE + RESTRICTION + PERMISSION</b>,
 (unless a different License is specifically mentioned)<b>:</b><dl>
 <dd> 
  <b class="b">•</b> GNU General Public License Version 3 
  (<a href="https://www.GNU.org/licenses/gpl-3.0.en.html" target="_blank">GPL v3</a>).<br />
  <b class="b">•</b> Do Not Use This To Kill/Harm/Violate (or Steal-from)(Any) Human/Community,Earth,etc.<br />
  <b class="b">•</b> This-Project/Scripts Based Features Must Exist+Available In Free/OpenSource Edition For Free.<br />
  <b class="b">•</b> Copyright <b>©</b> 2020 atErik (Erik T Ashfolk) (&lt;at&#69;rik＠Ö&#965;ťĹö&#333;ķ·ċ&#333;m;
  at&#69;rïķ＠&#65;śh&#70;ölķ·ć&#333;m&gt; Do Not Copy Eml-Adrs, Type In 
  English/<a href="https://en.Wikipedia.org/wiki/Basic_Latin_%28Unicode_block%29" target="_blank">basic-Latin</a> 
  Char, No Soliciting Permitted)&#46; All rights reserved.<br />
  <br />
  <b class="b">•</b> (All other trademarks, etc cited here are the property 
  of their respective owners&#46;)<br />
  <b class="b">•</b> (All other copyright items cited here are the copyright 
  of their respective author/creator&#46;)<br />
 </dl>
</div>
<br />

<br /><br />
History<b>:</b><br />
<b class="b">•</b> 2020-08-15 : Changed sentences to include our objectives about supporting most/any mail server scripts.<br />
<b class="b">•</b> 2020-08-10 : This project was created.
