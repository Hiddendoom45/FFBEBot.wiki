# Setting up your own local version of the bot

***
NOTE: this will tell you how to replicate the setup I have for the bot and is no means the only way to do things, you can follow it completely or use your own setup to host the bot.

1. Download, clone, w/e to get a local version of the repository. [Or click this link to download a zip of the repository](https://github.com/Hiddendoom45/FFBEBot/archive/master.zip)
2. Choose your choice of a java IDE or some method to compile the source files into a runnable jar file.
    - Eclipse is the IDE I use, you can download it [here](http://www.eclipse.org/downloads/eclipse-packages/), click the link for **Eclipse IDE for Java Developers** as it will have (for sure as I used this version) the necessary tools pre-installed.
    - Alternatively you can choose your own method to create a runnable jar file from .java source files, something along the terms should get you what you need, eclipse is a bit big and is probably unnecessary if all you're doing is compiling the code into a jar file. It is however very good if you'd want to edit or change the bot for yourself.
3. To import the repository to eclipse you can use 
4.The next step is to change a few static variables and create a few java files that are omitted from the repository for security reasons
    - navigate to global/record/Settings.java change the following line and replace the number with your own userID (this will allow you to run the commands that typically only I can run)
`public static final String ownerID="206193542693912578";`
    - Additionally replace "Secrets.token" with your bot token, in double quotes `public static final String token=Secrets.token;`
    -You will also need to download the following external Jar files, JDA(netdv8tion), JSoup, and optionally the Google Drive API(note if you don't download this then just delete all the code that shows up with error on eclipse(things should probably still work))
    -To setup the automatic saving of the important java files on google drive
[Placeholders, will be a while before next edit >> general idea of what to do]


-enabling google drive api on google account stuff, generating token etc

-compiling and running as a runnable jar

-optional: using heroku as deployment method following their tutorial for java and some shenanigans to run w/ a typical runnable jar file(this is the more difficult part to figure out)

-Additional stuff on how to edit some static variables for the summon simulator etc,(also potentially create some impossible scenarios for fun)

-short guide on how to get it to reload data automatically

TODO: actually complete this guide 
