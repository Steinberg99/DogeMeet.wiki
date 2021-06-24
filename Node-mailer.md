# Node-mailer

Voor het vak back-end heb ik gekozen voor de onderstaande topic:
| #10 - Send registration e-mails with Node-mailer |
| --- |
| You can use node-mailer to send e-mails to users. For example, when they are trying to log in. |

### Implementatie
In dit project wil ik nodemailer gaan gebruiken in combinatie met [mijn feature](komtnog), het aanmaken van profielen. Nadat de gebruiker zijn naam, email en wachtwoord heeft gestuurd, krijgt de gebruiker een mail binnen met de ingevoerde gegevens zodat de gebruiker deze later kan terug zien.

# Node-mailer
Nodemailer is een node.js module waarbij je emails kan verzenden vanaf jouw eigen server. Het fijne aan nodemailer is dat je het kan toepassen op verschillende manieren in je project. Denk aan het sturen van een email na registratie, een bevestigingsmail, een mail nadat je een formulier hebt opgestuurd, nieuwsbrieven, wachtwoord wijzigen en noem maar op. 

### SMTP
Nodemailer maakt gebruikt van SMTP dat staat voor 'Simple Mail Transfer Protocol'. Dit protocol wordt gebruikt om een email over het internet te versturen. Hoe gaat dit in zijn werking? Eerst specificeer je de afzender van het bericht, daarna de ontvanger(s) en vervolgens de verzendgegevens en de inhoud van de email. In nodemailer zijn dit de drie stappen:

**1. Transporter object**

```
// create reusable transporter object using the default SMTP transport`
    let transporter = nodemailer.createTransport({`
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
  });`
```

**2. Mail options**
```
var mailOptions = {
  from: "sender@server.com",
  to: "receiver@sender.com",
  subject: "Message title",
  text: "Plaintext version of the message",
  html: "<p>HTML version of the message</p>"
};
```
**3. Transporter.sendmail method**
```
  await transporter.sendMail({

  });
```


## Gmail en OAuth2
Voor deze applicatie ga ik gebruik maken van Gmail. Gmail is een makkelijke manier om emails te verzender maar is tegelijkertijd ook streng beveiligd, wat geheel terecht is aangezien de tijd waarin we leven en veel geheime gegevens online staan. Daardoor proberen ze alle verdachte activiteiten zoveel mogelijk te blokkeren. 

### Less secure apps
Aan het begin van het project heb ik gebruik gemaakt van de 'Less secure' apps mogelijkheid die Gmail als optie geeft. Met Less secure bedoelen ze gebruikers die gebruik maken van een 'normaal' wachtwoord en gebruikersnaam. Dit kan je gebruiken in de testfase maar is zeker niet aan te raden als je app live gaat. Dit brengt veel veiligheidsrisico's met zich mee. Hier kan je ook tegen aan lopen als je je applicatie gaat deployen op bijvoorbeeld Heroku. Gmail blokkeert je sign-in om nodemailer te gebruiken omdat het een 'onbekend' device (locatie) is. Dit probleem kan je tijdelijk op lossen door [DisplayUnlockCaptcha](https://accounts.google.com/DisplayUnlockCaptcha) te gebruiken of door je wachtwoord veiliger te maken door verschillende tekens, nummers en hoofdletters toe te voegen. Maar nogmaals, dit is niet aan te raden.

### OAuth 2.0
Wie Gmail zegt, zegt ook OAuth2. Het is van goed belang om je applicatie goed af te schermen en na te denken over de beveiliging van je applicatie. Gmail maakt hiervoor gebruik van OAuth2. OAuth2 staat kort voor Open-standard Authorization protocol (of framework). Met OAuth kun je derde partijen veilig toegang geven. Een voorbeeld is dat een Applicatie op jouw telefoon vraagt om te verbinden met Facebook. OAuth werkt met tokens in plaats van wachtwoorden en geeft dus nooit je wachtwoord vrij tussen partijen. De tokens bevatten allerlei informatie over de aanvrager en kan dus ook rechten en claims bevatten. Vandaar de beperkte toegang.

Een acces token is ook maar beperkt geldig (een uur). Na een uur geeft dit token geen toegang meer en moet je weer opnieuw een token aanvragen. Als de acces token ooit in de verkeerde handen vallen dan heeft deze persoon ook maar beperkte toegang tot jouw applicatie en blijft de schade (hopelijk) beperkt. Een acces token kan worden aangevraagd door middel van een **client ID** en een **client Secret**.

Als je als gebruiker ergens ingelogd bent op een website of applicatie dat gebruikt maakt van OAuth2 dan zou je in principle na een uur opnieuw moeten inloggen omdat de acces token is verstreken. Voor dit soort gevallen kan je gebruik maken van de refresh token. Met een refresh token kan je een nieuw acces token aanvragen zonder je gegevens weer helemaal opnieuw in te vullen. Een refresh token is wat langer geldig. Als je een nieuwe acces token gaat aanvragen dan moet je ook je client ID en je client secret meegeven. Je kan niet met je refresh token een acces token aanvragen. Als je refresh token ooit in de verkeerde handen valt dan kan de persoon hier niks mee omdat ze je client ID en client secret niet hebben.

***

### Bronnen

_1. How to send email using Gmail API (uses OAuth2 and nodemailer). (2020, 9 november). YouTube. https://www.youtube.com/watch?v=-rcRf7yswfM&ab_channel=yoursTRULY_

_2. Sobers, R. (2018, 31 augustus). What is OAuth? Definition and How it Works. Inside Out Security. https://www.varonis.com/blog/what-is-oauth/_

_3. Duff, W. (2021, 5 februari). What Is an SMTP Server? SendGrid. https://sendgrid.com/blog/what-is-an-smtp-server/_

_4. Reinman, A. (z.d.). Using Gmail :: Nodemailer. Nodemailer. Geraadpleegd op 20 juni 2021, van https://nodemailer.com/usage/using-gmail/_

_5. Reinman, A. (z.d.-a). OAuth2 :: Nodemailer. Nodemailer. Geraadpleegd op 20 juni 2021, van https://nodemailer.com/smtp/oauth2/_