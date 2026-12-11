# Eastern Shore of Virginia National Heritage Area


**Website:** [https://esva-heritage.github.io/](https://esva-heritage.github.io/)  
**Repository:** [https://github.com/esva-heritage/esva-heritage.github.io](https://github.com/esva-heritage/esva-heritage.github.io)



## Table of Contents

1. [About the Project](#about-the-project)
2. [Website Sections](#website-sections)
3. [Built With](#built-with)
4. [Repository Structure](#repository-structure)
5. [Configuration](#configuration)
   1. [Site Variables](#site-variables)
   2. [Posts](#posts)
   3. [Understanding the homepage](#understanding-the-homepage)
   4. [Managing navigation and site settings](#managing-navigation-and-site-settings)
   5. [Adding images and photo credits](#adding-images-and-photo-credits)
   6. [Updating the engagement form and historical chapters](#updating-the-engagement-form-and-historical-chapters)
   7. [Publishing Changes](#publishing-Changes)
6. [Features](#features)
   1. [Disqus](#disqus)
   2. [Social Media Icons](#social-media-icons)
   3. [Syntax Highlighting](#syntax-highlighting)
   4. [Markdown](#markdown)
7. [Credits and License](#credits-and-license)



## About the Project

This repository contains the source code and content for the Eastern Shore of Virginia (ESVA) National Heritage Area feasibility-study project. The site documents and supports the community-driven feasibility study exploring whether the Eastern Shore of Virginia should become a **National Heritage Area (NHA)**.

The website is intended to help residents, organizations, visitors, and other stakeholders learn about the study, explore the region's historic and cultural resources, and contribute local knowledge. It highlights the relationship between heritage conservation, community identity, and locally informed economic development.

This website was developed as part of the University of Virginia's PLAC 4010 capstone project in collaboration with the Eastern Shore of Virginia Tourism Commission and the ESVA Chamber. The project was completed by students Omer Aziz-Quintana, Bidushi Basnet, Daniel Fleming, and Katherine Williams, under the guidance of Professor Barbara Brown Wilson. The website is intended to serve as a public-facing resource for the Eastern Shore of Virginia National Heritage Area feasibility study.

**Project status:** The website documents an ongoing feasibility study. It does not indicate that the Eastern Shore of Virginia has already been designated as a National Heritage Area. Designation requires additional steps beyond the feasibility study, including federal legislation.

## Website Sections

The public website is organized around three primary sections:

- **The Study** – Explains the National Heritage Area concept, why the Eastern Shore is considering designation, what a feasibility study involves, and answers frequently asked questions.
- **The Shore** – Introduces the Eastern Shore's history, culture, and heritage through a collection of historical overview chapters. Each chapter is maintained as an individual Markdown page in the pages directory.
- **Community Engagement** – Describes why public participation matters, poses questions to help identify important places and underrepresented stories, and provides a way for community members to contribute to the study.

The home page introduces the project and provides access to these sections. Site navigation and social media links are configured in `_data/settings.yml`.

## Built With

The website is built with:

- **[Jekyll](https://jekyllrb.com/)** – Static site generator that converts Markdown, HTML, layouts, and data into a website.
- **[GitHub Pages](https://pages.github.com/)** – Hosting and publishing platform.
- **Liquid, HTML, and Markdown** – Used for page templates and content.
- **Sass/SCSS and CSS** – Used to style the site.

The project is based on the **[Millennial Jekyll theme](https://github.com/LeNPaul/Millennial)**. The repository's Jekyll configuration includes the `jekyll-paginate`, `jekyll-sitemap`, `jekyll-feed`, and `jekyll-seo-tag` plugins.

## Repository Structure

The repository is organized into several directories that control the website's content, appearance, and functionality.

```bash
├── _data
│   └── settings.yml          # Navigation, social links, and theme settings
├── _includes                 # Reusable website components
│   ├── head.html             # Page metadata and linked resources
│   ├── header.html           # Website header and navigation
│   ├── footer.html           # Website footer
│   └── featured-post.html    # Homepage feature cards
├── _layouts                  # Templates controlling page structure
│   ├── default.html          # Overall website layout
│   ├── home.html             # Homepage layout
│   ├── post.html             # Main section page layout
│   └── page.html             # Individual chapter page layout
├── _posts                    # Main website sections
│   ├── 2026-10-29-the-study.md
│   ├── 2026-10-29-the-shore.md
│   └── 2026-10-29-engagement.md
├── _sass                     # Theme styling files
├── assets
│   ├── css
│   │   ├── main.scss         # Main custom stylesheet
│   │   └── syntax.css        # Code syntax highlighting
│   └── img                   # Website images
├── pages                     # Individual historical overview chapters
├── .gitignore                # Excludes generated files and local directories
├── 404.md                    # Custom not-found page
├── Gemfile                   # Ruby dependency configuration
├── LICENSE.md                # MIT license for the theme
├── README.md                 # Project documentation
├── _config.yml               # Site-wide configuration
├── favicon.ico               # Website icon
├── index.html                # Homepage entry point
├── millennial.gemspec         # Theme and Ruby dependencies
└── rss-feed.xml              # Custom RSS feed template
```

The `_posts/` directory contains the three primary website sections, while the `pages/` directory contains the individual historical overview chapters linked from The Shore page.

## Configuration

### Site Variables

The website's configuration is controlled primarily through two files:

- **`_config.yml`** – Controls the overall Jekyll configuration, including the website title, description, permalink structure, and installed plugins. The site title and description are also used in the website's footer.

- **`_data/settings.yml`** – Controls the website's navigation menu, social media links, email link, and other theme-specific settings, including Disqus and Google Analytics options.

When updating navigation links, make sure the URL corresponds to the permalink of the appropriate page or post. Changes to the website's appearance should generally be made in `assets/css/main.scss` or the relevant files in `_sass/`.

### Posts

The primary sections are posts in _posts/. The current examples are:
- _posts/2026-10-29-the-study.md
- _posts/2026-10-29-the-shore.md
- _posts/2026-10-29-engagement.md

Jekyll post filenames begin with a date in YYYY-MM-DD format. The remaining filename supplies the post slug used by the site's /:title permalink setting. When creating or renaming a post that appears in the main menu, make sure its resulting URL matches the corresponding url in _data/settings.yml.

A typical post front matter block in this repository looks like:

```
---
layout: post
title: "The Study: Our Heritage's National Significance"
author: "ESVA Heritage"
categories: resources
tags: [esva]
image: ESVA_study.jpg
image_alt: "Description of what is visible in the photograph."
---
```

layout identifies the layout used to display the content. title determines the page heading, while author identifies the content's author. categories and tags provide organizational information. image identifies the featured image stored in assets/img/, and image_alt provides alternative text describing that image. Whenever a featured image is included, provide meaningful alternative text. To reorder posts, change the date in their filename.

### Understanding the homepage

The homepage is generated automatically using the posts in the _posts directory. The index.html file identifies the homepage layout, while _layouts/home.html and _includes/featured-post.html control how the featured sections appear. To add or update a section displayed on the homepage, edit the corresponding post in _posts/. You generally do not need to edit index.html when making routine content changes.

### Managing navigation and site settings

- Edit `_data/settings.yml` to change the navigation menu, social media links, contact link, and other theme settings.
- Edit `_config.yml` to change site-wide Jekyll settings, the site title and description, permalink behavior, or the configured plugins.
- When adding a new page that should appear in the main menu, add its name and URL to the `menu` list in `_data/settings.yml`.

### Adding images and photo credits

1. Add the image file to `assets/img/` (or the relevant existing asset folder).
2. Reference it from a page or post using the correct path. For example:

   ```markdown
   ![A description of what is visible in the photograph](/assets/img/example-image.jpg)
   ```

3. Write useful alternative text that conveys the image's relevant content. Avoid using a filename or generic wording as the description. 
4. Add a visible photo credit near the image when a credit is required. Include the photographer, organization, archive, or other source as appropriate, and make sure the credit is accurate. The code for the photo credit goes as follows:

```
 <figure class="photo-credit">
  <figcaption>
    Photo credit: Image provided by the appropriate organization.
  </figcaption>
</figure>
```

5. Check that the image loads on the published website and that it displays properly on mobile and desktop screens.

Do not assume that an image is free to reuse simply because it is available online. Confirm usage rights and retain any required attribution.


### Updating the Engagement Forms and Historical Chapters

**Community Engagement Form**

The Community Engagement page contains an embedded Microsoft Forms questionnaire that allows visitors to contribute information to the feasibility study.

The form is managed through Microsoft Forms. To change its questions or response settings, edit the form through its Microsoft Forms account. The iframe embedded in `_posts/2026-10-29-engagement.md` controls how the form appears on the website.

**Historical Chapter Forms**

Each of the eight historical overview chapters also contains its own embedded Microsoft Forms questionnaire. These forms allow visitors to provide feedback specific to the historical topics covered in each chapter.

To update a chapter's questionnaire:

1. Edit the appropriate Microsoft Form to change its questions or response settings.
2. Locate the corresponding Markdown file in the `pages/` directory.
3. If the embed code needs to be replaced, update the iframe at the bottom of that chapter's Markdown file using the new embed code from Microsoft Forms.
4. Verify that the correct form appears on the corresponding chapter page and that it accepts responses.

Each chapter has its own unique form and embed code. Do not reuse the embed code from another chapter.

**Adding Historical Chapters**

To add a new historical chapter:

1. Create a new Markdown file in the `pages/` directory.
2. Include the appropriate front matter, including its title, layout, and permalink.
3. Add a link to the new chapter in `_posts/2026-10-29-the-shore.md`.
4. Create and embed a corresponding Microsoft Forms questionnaire if chapter-specific feedback is desired.
5. Check that the page, images, credits, and embedded form display correctly on the published website.

Sample Historical Chapter front matter:

```
---
layout: page
title: "New Historical Chapter"
category: page
permalink: /new-historical-chapter/
author: "author name"
---
```

Each chapter should include meaningful alternative text for images and appropriate photo credits.

### Publishing Changes

The public website is hosted through GitHub Pages at [https://esva-heritage.github.io/](https://esva-heritage.github.io/).

A typical update workflow is:

1. Create a branch for the change.
2. Edit the relevant page, post, image, stylesheet, or configuration file.
3. Preview the site locally with `bundle exec jekyll serve`.
4. Check links, images, alternative text, photo credits, navigation, and embedded content.
5. Commit and push the changes.
6. Check the repository's **Actions** tab and **Settings → Pages** if the published site does not update or a build fails.

Allow the GitHub Pages build to complete, then review the live website to confirm that the changes appear as expected.


## Features

### Disqus

Millennial supports comments at the end of posts through [Disqus](https://disqus.com/). In order to activate Disqus commenting, set `disqus.comments` to true in the `_data/settings.yml` file. If you do not have a Disqus account already, you will have to set one up, and create a profile for your website. You will be given a `disqus_shortname` that will be used to generate the appropriate comments sections for your site. More information on [how to set up Disqus](http://www.perfectlyrandom.org/2014/06/29/adding-disqus-to-your-jekyll-powered-github-pages/). Currently, Disqus commenting is disabled.


### Social Media Icons

All social media icons are courtesy of [Font Awesome](http://fontawesome.io/). You can change which icons appear, as well as the account that they link to, in the `settings.yml` file in the `_data` folder.

### Syntax Highlighting

Millennial provides syntax highlighting through [fenced code blocks](https://help.github.com/articles/creating-and-highlighting-code-blocks/). Syntax highlighting allows you to display source code in different colors and fonts depending on what programming language is being displayed. You can find the full list of supported programming languages [here](https://github.com/jneen/rouge/wiki/List-of-supported-languages-and-lexers). Another option is to embed your code through [Gist](https://en.support.wordpress.com/gist/).

### Markdown

As always, Jekyll offers support for GitHub Flavored Markdown, which allows you to format your posts using the [Markdown syntax](https://guides.github.com/features/mastering-markdown/).


## Credits and License

This site is based on the Millennial Jekyll theme by Paul Le. The repository includes the theme's MIT license in LICENSE.md; retain the required copyright and license notice when redistributing the covered theme code.

The theme's MIT license should not be assumed to cover every photograph, map, document, or item of project content in the repository. Check each asset's own permissions and attribution requirements.
