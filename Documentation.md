Application Specific Documentation
===

In this page we attempt to explain all of the little implementation and configuration details in HackTheArch.  If you see something missing, let us know and we'll get it updated.

**Image File Storage**
----------------------
You have a couple of options for utilizing the image storage feature for problems.  
* You can link a problem directly in the image text using the html <img> tag
* You can use the built-in image uploader which can be configured as follows:
  - (Default setup) You can use Carrier-Wave and Google Cloud Storage which can be configured in `config/initializers/carrier_wave.rb`.  It's currently set to use environment variables with your Google Cloud Storage api keys which can be set in your cloud environment.
  - You can use an alternate uploader or store files locally by modifying the `app/uploaders/picture_uploader.rb` file.

**Payment via Stripe**
----------------------
HackTheArch implements [Stripe](https://stripe.com) for your convenience in collecting payment for a competition.  By default, the API keys need to be stored in the database (which can be done in the admin console).  They can alternatively be configured to be stored in environment variables in `config/initializers/stripe.rb`.  If enabled, the amount to be charged is in one penny increments in USD (500 = $5.00).

**Secure Connection**
---------------------
It is **highly** suggested that this application runs over a secure connection and by default will (when deployed to [Heroku](https://heroku.com)).  The web server config can be found in `config/puma.rb`.

**Activation E-Mail & Password Resets**
----------------------------------------
HackTheArch is configured by default to log outbound e-mail messages (instead of sending them) unless running in a [Heroku](https://heroku.com) environment with the 'SendGrid' add-on active.  If SendGrid is active, then e-mails will be sent normally.  E-mail messages can be modified by modifying the files in the `app/mailers` directory.

Gravatar:
---------
HackTheArch by default uses Gravatar for profile pictures.  This functionality is handled in `/app/helpers/users_helper.rb` and uses this link [http://gravatar.com/emails](http://gravatar.com/emails) to allow users to modify theirs.