
You want to help us developing Mirakel? Great! We changed our development process a bit to improve our code quality and to support the old android versions furthermore.

## Clone our repo

We use gerrit to review patches.

0. Install the [android sdk](https://developer.android.com/sdk/index.html)

1. Create an account on our [gerrit instance](https://gerrit.azapps.de/r/), add your [public key](https://gerrit.azapps.de/r/#/settings/ssh-keys)

2. Add the following lines to your `~/.ssh/config`:
  ```sh
Host gerrit.azapps.de
  	IdentityFile ~/.ssh/[YOUR KEY-FILE]
	User [YOUR GERRIT-USERNAME]
  ```
3. Clone the source code and add the commit hook for gerrit.
  ```sh
$ git clone https://YOUR-GERRIT-USERNAME@gerrit.azapps.de/r/MirakelX/mirakel-android && scp -p -P 29418 YOUR-GERRIT-USERNAME@gerrit.azapps.de:hooks/commit-msg mirakel-android/.git/hooks/
  ```

4. Add some configurations:
  * copy `mirakel-android/local.properties.dist` to `mirakel-android/local.properties` and change the path to the sdk directory in this configuration file
  * copy `mirakel-android/new_ui/local.properties.dist` to `mirakel-android/new_ui/local.properties`
  * copy your [debug keystore](https://developer.android.com/tools/publishing/app-signing.html#debug-mode)to `mirakel-android/new_ui/debug.keystore` and `mirakel-android/dashclock/debug.keystore`


That's it. You should now have a fully working Mirakel-environment and you can start developing!

## Using Android Studio
Get the Android SDK and Android Studio from [here](http://developer.android.com/sdk/index.html)

`File` → `Import Project`

Start developing ;)


## Using Eclipse

Do not use Eclipse. We do not support Eclipse anymore

## Using Gradle

The simplest way to build Mirakel using Gradle is:
```sh
$ ./gradlew build
```
Of course there are some more tasks you can do:
```sh
$ ./gradlew tasks
```
Now you should see all the possible tasks. Just select one and build it with `gradle [taskname]`

**Happy hacking!**

## Developing

### Code structure

This part could be not up to date. Last change: 2015-06-14

We have structured our code in the following projects:

#### Helper libraries


This stuff you mostly do not need to touch. It is working fine.

* */changelog/* Show the changelog on startup after an update.
* [*/colorpicker/*](https://github.com/LarsWerkman/HoloColorPicker)
* */colorpickerpreference/* The colorpicker for using in the preferences.
* [*/date-time-picker/*](https://github.com/flavienlaurent/datetimepicker) A modified picker for pick a date and a time simultaneously
* [*/donationslib/*](https://github.com/dschuermann/android-donations-lib) Donation library supporting Paypal, Flattr and Google Play
* [*/ilovefs-android/*](https://github.com/azapps/ilovefs-android) An information dialog displayed on the I love FS day

#### New_ui

The main part of Mirakel containing the new UI.

#### Model
Here you can find our models. They are responsible for communicating with the database and represents our data structures.

#### tw_sync
Everything which has something to do with the taskwarrior sync.

#### Settings
Everything which has something to do with the settings part of mirakel.



#### Widget
Everything for the widget. Because Android < 3 has bad support for widgets there are some hacks needed.

#### Helper
Here is everything which we may need in other places. It would be nice to restructure this library.

Third party stuff:

* [*au.com.bytecode.opencsv*](http://opencsv.sourceforge.net/) The OpenCSV library for parsing CSV Files
* [*org.dmfs.provider.tasks*](https://github.com/dmfs/task-provider) The tasks provider used for the CalDAV sync

* *de.azapps.tools*
  * *FileUtils* Stuff for working with files
  * *Log* A wrapper for the Android Log class. Supports writing Logs to files. Use this class when you want to log something.
* *de.azapps.mirakel.helper*
  * *error* Classes for improved error handling
  * *\*.java* specialized helper classes for different purposes

### Tools
Tools we use for developing:

Suggestions for more/better tools are welcome!

* [*Android Studio*](https://developer.android.com/sdk/installing/studio.html) We use Android Studio, because it will be the future of android developing.
* [*Gradle*](http://www.gradle.org/) For building Mirakel
* [*Gerrit*](https://code.google.com/p/gerrit/) For Code review. Our gerrit instance you can find here: [https://gerrit.azapps.de/r/](https://gerrit.azapps.de/r/)
* [*Github*](https://github.com/MirakelX/mirakel-android/) For publishing the source code and Issue tracker
