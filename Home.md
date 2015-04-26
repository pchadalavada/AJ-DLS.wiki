#Welcome to the AJ-DLS wiki!#

###Zurb Foundation###

Our projects are built using Zurb Foundation. Foundation is an easy to use, powerful, and flexible framework for building prototypes and production code on any kind of device.

Link: [Zurb Foundation Documentation](http://foundation.zurb.com/docs/)

---

###SASS###

SASS is short for Syntactically Awesome Style Sheets. It is the most mature, stable, and powerful professional grade CSS extension language in the world.

Link: [SASS Guide](http://sass-lang.com/guide)

We heavily utilize SASS variables, partials, and mixins to make the DLS more maintainable. SASS allows for the reuse of values within CSS and can use basic math, operations, and functions. By keeping our markup [DRY](http://en.wikipedia.org/wiki/Don%27t_repeat_yourself) we can essentially change the whole look and feel of a project by simply updating a few values in the [`_base.scss`](https://github.com/capitalJT/AJ-DLS/blob/master/scss/_base.scss) file, saving ourselves a lot of time and sanity. 

Our goal is to adopt [SMACSS](https://smacss.com/book/categorizing) to help improve our workflows and keep our code organized.

---

###JavaScript###

Here's a list of some of the libraries that we've while creating the DLS

- Main Library - [jQuery](https://jquery.com/)
- Carousels - [Slick.js](http://kenwheeler.github.io/slick/)
- Templating - [Handlebars.js](http://handlebarsjs.com/)

At the moment Handlebars is only used in the Opinions section of the [Template Article Detail Page](http://dls.aljazeera.net/template-article-detail.php).

---

###Logos###

The AJMN Logo template is an Adobe Illustrator file that includes the vector logos for all Al Jazeera products and divisions.

Download: [AJMN Logos](http://dls.aljazeera.net/downloads/ajmn-logos.zip)

---

###Apple Touch Icons###

The contents of this zip file include:

- favicon.ico (64x64)
- apple-touch-icon-57x57-precomposed.png
- apple-touch-icon-72x72-precomposed.png
- apple-touch-icon-114x114-precomposed.png
- apple-touch-icon-144x144-precomposed.png

Download: [AJMN Apple Touch Icons](http://dls.aljazeera.net/downloads/ajmn-touch-icons.zip)

---

###AJMN Style Guide###

We have produced these brand guidelines to help you create effective communications that reflect who we are and what we stand for. This link points to a pdf hosted on Dropbox.

Download: [AJMN Brand Guidelines](https://www.dropbox.com/s/un2siz7zw13zt1l/AJMN_Brand_Guidelines_WIP_11.2.pdf?dl=0)

---

###AJMN Typefaces###

The Al Jazeera Media Network corporate typefaces are **Al Jazeera Arabic** and **Helvetica Neue LT Pro**. 

These typefaces should be used for all application.

**Note:** All design files within this resource page are dependent on these typefaces being installed on your machine.

- Download: [Al Jazeera Arabic](http://dls.aljazeera.net/downloads/Al-Jazeera-Arabic.zip)
- Download: [Helvetica Neue LT Pro](http://dls.aljazeera.net/downloads/Helvetica-Neue-LT-Pro.zip)

Typefaces CSS properties:

    h1, h2, h3, h4, h5, h6{
      font-family: 'Helvetica-Neue-LT-Bold', Helvetica, Roboto, Arial, sans-serif;
      font-weight: normal;
      font-style: normal;
      color: #222222;
      text-rendering: optimizeLegibility;
      margin-top: 0.2rem;
      margin-bottom: 0.5rem;
      line-height: 1.4;
    }
    h1{
      font-size:2.75rem; //44px
    }
    h2{
      font-size:2.3125rem; //37px
    }
    h3{
      font-size:1.6875rem; //27px
    }
    h4{
      font-size:1.4375rem; //23px
    }
    h5{
      font-size:1.125rem; //18px
    }
    h6{
      font-size:1rem; //16px
    }
    p{
      font-size:1rem; //16px
      line-height:1.5rem; //24px
      margin-bottom:10px;
    }

---

###AJMN Icons###

These are the official icons for all Al Jazeera products and designs. They are incredibly light weight when used for the web. Because it’s a single font file instead of multiple images, it requires just one HTTP request, which is great for site performance. They can be scaled smoothly to any size, and styled easily using CSS.

- Live: [AJMN Icon Font Reference](http://capitaljt.github.io/AJMN-icons/)
- Link: [AJMN Icon Font GitHub Repo](http://github.com/capitalJT/AJMN-icons/)
- Download: [AJMN Vector Icons - SVG Icons](http://dls.aljazeera.net/downloads/ajmn-icon-font/ajmn-icon-svg.zip)

---

###List of Gists###

These gists provide the markup for most of the components within the DLS. Most of them have style rules that are dependent on variables from the [AJMN SASS base partial](https://gist.github.com/capitalJT/af063785082adc4e9c77). If you don't have `_base.css` imported in your `app.scss` above the following rules / imports you will run into errors.

- [AJMN Forms](https://gist.github.com/capitalJT/c71f0c898fd52c501a96)
- [AJMN Accordian](https://gist.github.com/capitalJT/13d3120ac48cfdd55fc8)
- [Slick Full-Width Slick Carousel](https://gist.github.com/capitalJT/05fd31882a9e257eb83a)
- [Slick Contained Slick Carousel](https://gist.github.com/capitalJT/cd22fbb22f3f0381c4d3)
- [AJMN Brightcove Video Example](https://gist.github.com/capitalJT/21ce564ba83e53b340ac)
- [AJMN Social Icons](https://gist.github.com/capitalJT/e155be7a18531079ba4a)
- [AJMN Hero](https://gist.github.com/capitalJT/0d388ec30882f6c7b3d7)
- [AJMN Comment List](https://gist.github.com/capitalJT/0d388ec30882f6c7b3d7)
- [AJMN Brand Bar](https://gist.github.com/capitalJT/cfdcf8b714e6e5fd8627)
- [AJMN Pagination](https://gist.github.com/capitalJT/0aea27a434b234ba08b1)
- [AJMN Navigation](https://gist.github.com/capitalJT/11eebfca637c27b453e6)
- [AJMN Cards](https://gist.github.com/capitalJT/e5cb7aff69d39ba98465)
- [AJMN Bottom Call to Action](https://gist.github.com/capitalJT/53e4b953d7d2bab244e7)
- [AJMN Footer](https://gist.github.com/capitalJT/0dbc77b7dfa12c4c21b9)
- [AJMN Scroll-Top Function](https://gist.github.com/capitalJT/38f30381effa0818786e)


