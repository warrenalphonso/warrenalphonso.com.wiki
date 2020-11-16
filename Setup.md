I'm following [this guide](https://jfelix.info/blog/how-to-make-a-static-blog-with-next-js), but I'm not sure I need all the packages it's installing. The guide uses React Markdown, but I want to try using [MDX](https://mdxjs.com/). [gray-matter](https://www.npmjs.com/package/gray-matter) is a good idea; I liked Jekyll's front-matter concept. 

There were a lot of CSS-related packages I wasn't sure I'd need: 
- [TailwindCSS](https://tailwindcss.com/docs/installation): Use this *instead* of React-Bootstrap. I'd like the fine-tuning it offers. See [this](https://themesberg.com/blog/design/tailwind-css-vs-bootstrap) and [this](https://blog.logrocket.com/tailwind-css-is-it-tomorrows-bootstrap-ebe560f9d00b/).
- [PurgeCSS](https://purgecss.com/): Works well with TailwindCSS and sounds like a good idea in general. 
- [PostCSS-import](https://github.com/postcss/postcss-import): I don't understand this... I think it's just a tool to make it easier to import CSS files?
- [Autoprefixer](https://github.com/postcss/autoprefixer): I think this just checks ["Can I Use?"](https://caniuse.com/) and converts our CSS to whatever the browser uses. 

On second thought, I'll keep all of them. 

Since I'm using MDX, it's much easier to dynamically import files (Next.js allow [this](https://nextjs.org/docs/advanced-features/dynamic-import)) when I want to inject JSX into a file. This means I should format frontmatter like [so](https://mdxjs.com/getting-started/#exports). Makes everything much cleaner, and I can drop `gray-matter` which is a pretty big npm package. 