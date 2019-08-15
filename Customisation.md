This pages describes how to edit the application to customise it for own benefits.
> The file structure can vary in future versions and make those incompatible. Don't forget to reload the page without caching, 
after an change was made. (CTRL+F5 in the browser)

## Change the background & logo
It's very easy to change the background and logo against custom variants.
The files for this can simply be edited and run without further adjustments.

* Go to path "\wwwroot\Content\Theme"
* Edit the logo and background image
* Save and run

![Example theme](https://static.irmaonair.com/other/github/web-theme.png)

## Add a language (i18n)
To add a custom translation for the frontend, a new json file is needed.
Also the language option must be added into the selection box.
> In this example we will add the Italian language.

* Go to path "wwwroot\Content\locals"
* Create a language file with a [valid identifier](https://github.com/fullcalendar/fullcalendar/tree/master/locale).
> Note: This identifier needs to be valid with the fullcalendar framework.
* Copy over the english content as an base template and begin to translate.
* Save the new json. (it.json)
* Go to path "Views\Shared" and edit the "_Layout.cshtml" file.
* Find the "langSelect" selectbox and add a line with a language as option.

``` <option value="it" data-content='<span class="flag-icon flag-icon-it"></span> Italiano'>Italiano</option> ```

* Save and run