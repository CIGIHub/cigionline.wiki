1. Create theme folder in /static/themes/[theme_name]
  * Create index.js 
  * Create css folder and scss file in it
2. Add theme to webpack.config.js under `entry`
3. Create theme templates under /templates/themes/[theme_name]/[page_type].html
  * Load webpack_loader and populate theme_css and theme_js blocks with theme bundle