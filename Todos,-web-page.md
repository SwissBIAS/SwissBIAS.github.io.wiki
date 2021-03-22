## Jekyll based webpage for SwissBIAS

We are currently using the "minimal-mistakes" theme, but this can be changed if needed - just be aware that not all themes are compatible with GitHub generating the site.

### All editors, please:

1. Look at current site and make suggestions (here or google doc) re. overall layout
2. Don’t add too many members yet, as the formatting of what info we request is expected to change
3. Play with or create your own member file, as described in the README in GitHub
4. When making suggestions or contributions: Be creative, but remember we don’t aim for the worlds’s best website, rather something that functions
5. Play with the skins (value of minimal_mistakes_skin in _config.yml), or just look at screenshots in link below
6. If curious, look at possible extra features (custom sidebars, TOCs, images, etc here: https://github.com/mmistakes/minimal-mistakes)
7. Think about if GitHub issues is a better approach than todo lists in this wiki
8. Consider useful information for the right part of screen - currently kept empty except for on the home page

### More technical todo list for Jekyll site
1. Figure out how to generate overview of member-tags (currently only functional for blog-post tags)
2. **DONE** (@Guillaume) Figure out how to remove “FEED” from footer
3. **DONE** (Simon) Add Google Analytics to site for tracking traffic
4. **DONE** (@Guillaume)  Add search function (Google)  
  4.1 **DONE** (Simon) Changed to Lunr, since Google didn't return any results  
  4.2 **DONE** (Simon) Changed back to Google since lunr only searches "posts" and "collections" (members are a collection). Still no results, likely due to it taking Google days/weeks to index a site (confirmed by [restricting an advanced Google search to the site](https://www.google.com/advanced_search?q=welcome+site:https://swissbias.github.io&lr&hl=en&as_qdr=all&sxsrf=ALeKk00br1nAGIy5VXSInorB7TrXnmuuvA:1614951588810), finding nothing)
5. Add possibility for comments? (low priority)
6. **DONE** Add email address info@swissbias.ch and make sure somebody reads it
7. Add Twitter to front page (easy)
8. **DONE** (Romain) Secure custom domain: [swissbias.ch](www.swissbias.ch) and [swissbias.org](www.swissbias.org)
9. **DONE** (Romain) Link to swissbias.github.io from custom domains
10. Figure out how to publish site directly to our custom domain(s)
11. **DONE** (Simon) Fix search function (doesn't find anything on the site - I (Simon) had a similar problem with own site in the past)  
  11.1 Required the addition of an HTML tag from google to the head section of the landing page. Achieved by adding the tag to `_includes/head.hml`
12. **Done** (Guillaume) Add calendar of events (monthly meetings! also training events?)