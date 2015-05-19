```folder
app/
  _jade/
	client-templates/
    includes/
	  mobile/
      svg/
    layouts/
    mixins/
  assets/
	icons/
    images/
    video/
    ...
  js/
	bower/
    app.js
    ...
  styles/
	base/
    browser/
    mixins/
    modules/
```
##### Clean and scale-able
You'll notice a few different things in this folder structure. 

`assets/`  
Isn't a normal folder name, but I got tired of keeping track of random folders like `audio/` or `fonts/` and not having a consistent location for them. Introducing, `assets/` lol. All of this crap get's copied over during a build, makes it an easy clean sweep.

`_jade/`  
Isn't normal either. I want to separate it from the legibility of the project structure, without putting it somewhere not contexual. In here, you'll see `client-templates/` which are your `.jade` files for turning into `templates.js` for use in the front end. They share mixins and layout properties with your static website, so you can build your dynamic HTML with the exact same tools as your static website. Hook up ExpressJS and go isomorphic if you want too! 

`svg/`  
Oh yeah, and don't miss where you can stash your re-useable SVG .jade files for **inline use** in your files. The code is so ugly I don't like it to be anywhere in a .jade file that I expect someone to read.