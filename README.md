# CSS parser bundle test

A small loading test. `index.cjs` is a bundled CSS parser that exports `parse` and `stringify`. It is library code and not written by me.

```bash
node -e "const css = require('./index.cjs'); console.log(css.parse('a { color: red }').stylesheet.rules.length)"
```

---

Copy kept by [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
