# How To Use It

Here are the basic steps for using cf-password-generator:

  * Edit `index.cfm` to personalize the salt on line 5.
  * Browse to the `index.cfm` file and generate some passwords.


# How It Works

cf-password-generator is basically two parts, the `index.cfm` and `password.cfc`. The index has a web form with two fields, Domain and Password, and a button, Generate. You paste the domain (or a full URL) into the Domain textbox and hit the button. What you're given back is a hashed password, sufficiently strong and unguessable. When the index posts, it creates a new instance of the password component by passing it the value from the Domain textbox and a custom salt that you create yourself.

This [salt](http://en.wikipedia.org/wiki/Salt_%28cryptography%29) is what keeps your passwords different and unguessable from someone else using cf-password-generator. It can be any sort of value, as long as it can be passed as a string. The default salt is "ENTER CUSTOM SALT". If you try to use cf-password-generator with the default salt, it will throw an exception, which serves as a good reminder more-so than a security feature.

The password component is pretty straightforward. It has three functions, init, getHash, and getDomain, and two properties, password and domain. getHash and getDomain return the properties password and domain respectively. The init function does all the work. It takes in domain, salt, and an optional algorithm (default is MD5).

First it checks to see if the default salt is still being used or if an empty salt was passed in. If so, it throws an exception. If not, it does some normalization on the domain that is passed in, removing protocol and www if either exist and trimming off anything after the domain. (This helps keep passwords consistent by reducing the domain to a known minimum.) Then it creates the password concatenating the domain and the salt and by using the optional algorithm.

The result is a 32 character string that is pretty tough to crack and cannot be reverse engineered.


# History

cf-password-generator, like a lot of open source projects, was born out of a need. Our need in this case was two-fold: to adopt strong passwords for the admin accounts of some of our web properties (primarily WordPress sites) and to make it easy for any developer on the team to get access to this password.

We considered, and rejected, the following strategies.

|Strategy|Rejection|
|--------|---------|
|Use the same password|If this password was cracked, all similarly-protected sites would be potentially compromised.|
|Store passwords in a file|If this file was stolen, all the sites would be compromised, as there is no security on the file. Also, the file could be lost or deleted.|
|Store passwords in a file on an encrypted disc|Much like the above, but this one was a little better since the file would be protected. Unfortunately, only one person could access the encrypted disc at a time.|

"What if we programmed something to generate the password for us?" Slowly the wheels started turning, the fingers started typing, and we had our cf-password-generator.


# Contribute

Do you want to help us out?

Check out the source and submit pull requests. Or you can submit an issue for us to take a look at.

We're open to comments, critiques and questions!