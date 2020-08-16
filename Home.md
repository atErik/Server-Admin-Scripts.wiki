# <b>Welcome to the Mail-Server-Scripts wiki!</b>
<br />
( adv = advanced . aka = also known as . )
<br /><br />

We are including Mail-server installation, configuration, etc scripts, & links to the actual author site for original codes.<br />
We are also including modified scripts to use known (mail server) projects, to increase/unlock few features to increase security & privacy, & few more basic functionalities.<br />
So we will modify these known projects: <b><a href="https://github.com/iredmail/iRedMail">iRedMail</a> Open-Source-Edition</b> (aka: <b>iRedMail-OSE</b>, iRM-OSE) & iRedAdmin-OSE/free-edition.
<br /><br />

<b>iRedMail+iRedAdmin DEVS HAVE DISABLED ALMOST-ALL FEATURES & CONFIGURATIONS in free-edition</b>, except around only four features of iRedMail-Pro & iRedAdmin-Pro (paid) edition, that are allowed to be configured through <a href="https://github.com/iredmail/iRedAdmin">iRedAdmin</a>-OSE / free-edition-panel ! And, still appears to be deceptively using the words "free" & "full-featured" & "mail-server", etc either in same sentence !!! Or in different sentences that are next to each other or one-after-the-other ! Another major issue is, it allows mail-server admin to download an **initial email** which contains config-info all passwords for all (initial) accounts, passwords of all databases, etc over (self-signed 2048bit-RSA based) weakly-encrypted IMAP/143/IMAPS/993 or POP3/110/POP3S/995 connection, which is opposite of good-or-best security practice ( which this project-devs are claiming to using! ) , and **iRedMail installer does not show those config-info directly to the server admin (immediately) after the (iRedMail) installation!**, or does not show config-info in that initial email over webmail based HTTPS/443 securely connected webpage (but initially webmail is also weakly-encrypted, as its using that 2048bit-RSA self-signed cert). As this initial-mail (config-info email) with private-info has traveled thru weakly-encrypted connection, all passwords in it are easily recoverable & not-private to whoever stored/cached/decrypted/viewed it, like: ISP, (internet connection data packet's) multiple traversing servers, etc.<ul>
<li> OSE / FREE-EDITION (iRedMail-OSE + iRedAdmin-OSE) features <b>:</b> (1) Only one/single admin user is allowed to manage all mail-user's & all domain's basic config, (2) admin panel can show multiple language based localized web interface, (3) option to manage unlimited number of mail domains, (4) limited set of options to create+configure unlimited number of mail users<b>.</b></li>
<li> PRO / PAID-EDITION (iRedMail-OSE + iRedAdmin-Pro) features <b>:</b> (1) RESTful API Interface, (2) Unlimited Mailing List/Aliases, (3) Unlimited Separated Domain Admin, (4) Advanced Domain Management (Relay, Backup MX, etc), (5) Advanced User Management (Per-user Relay, Mail forwarding, etc), (6) Self-Service (allows mail server end-user to manage Password, Mail Forwarding, Whitelists, Blacklists, Spam Policy, etc), (7) Service Control (enable/disable POP3, IMAP, SMTP, <a href="https://en.wikipedia.org/wiki/Sieve_%28mail_filtering_language%29)">Sieve filter</a>, Mail Forwarding, BCC, etc), (8) Spam/Virus Quarantining, View info (size, spam score, etc), (9) Throttling, (10) Whitelisting & Blacklisting (based on IP adrs/net, sender adrs, sender domain-name), (11) Searching Account, (12) Log Maildir Path of Deleted Dail User, (13) Log Admin Activities, (14) Fail2ban Integration (view banned IP adrs, Country/City, RDNS, log lines which triggered the ban, & unban when necessary), (15) Last login track (time, etc)<b>.</b>
</li>
</ul>
<br />

This project's objective is to <b>ENABLE security related & advanced features & configurations in iRedMail-OSE/free-edition</b>, iRedAdmin-OSE/free-edition, etc, to allow users to "<b>really enjoy</b>" a "<b>free</b>" edition for <b>free</b>, now that is clear & simple, and not-deceptive.<br />
<br />
Our objective is also to NOT-enable ALL PRO FEATURES in "free-edition", but ONLY those, which are essential for personal/private/team privacy, security, etc<b>.</b>  &#160;Mail server operator / admin who wants to use iRedMail,etc for medium to large scale commercial/office/retail-store etc based BIG-business/corporation/LLC, etc need+should use paid iRedMail-Pro,etc  &#160;Or they are free to use any other <b>open-source & FREE SCRIPTS that allow to configure all mail-server related open-source tools for creating full mail-server for free</b>, which we will also include in this Wiki, as part of this project<b>.</b>  &#160;We will support advanced feature requirements of <b>very-small-scale business</b> or <b>home-business</b>, as everyone need to work/earn for their minimal <b>survival</b>, & everyone has <b>Rights</b> to securely/privately communicate with others.
<br /><br />

We need to help each other, so please contribute/participate, Thank you in advance.
<br /><br />

<br />
History:<br /> 
* 2020-08-10 : This project was created.
