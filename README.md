# Syed Tanzim Akhter — portfolio

Live at **https://syed-tanzim-akhter.github.io**

A plain HTML/CSS/JavaScript site with no build step, hosted free on GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site. All the content sits in one block near the top of the `<script>` section. |
| `fonts/` | Archivo and Source Serif 4, self-hosted so the site loads fast and works without Google Fonts. |
| `assets/` | *(optional)* Images, such as screenshots of websites you've built. |
| `papers/` | *(optional)* PDFs of papers you choose to publish. |
| `cv.pdf` | *(optional)* Your CV. |

## Updating the content

Open `index.html` on GitHub, click the pencil icon, and edit the block between
`YOUR CONTENT` and `PAGE BUILDING`. Then click **Commit changes**. The live site
updates within a minute or two.

**Add a paper.** Copy one entry in `PAPERS` and change the fields:

```js
{
  title: "Paper title",
  course: "FIN301", semester: "Spring 2025", type: "Report", area: "finance",
  group: "Group of 4",
  summary: "One or two sentences on what the paper covers.",
  mine: "The part you did.",
  featured: 0, pdf: ""
},
```

- `area` is one of `finance`, `strategy`, `mis`, `other`. It decides which filter the paper appears under.
- `featured: 1`, `2` and so on shows it under *Selected work*, in that order. Use `0` or leave it out otherwise.
- To publish the PDF, upload it to a `papers/` folder and set `pdf: "papers/file-name.pdf"`.

**Add a course.** Add a line to `COURSES`: `["FIN301", "Corporate Finance"],`. Courses are grouped by subject automatically from the code.

**Contact details and CV.** Fill in `email` and `linkedin` in `PROFILE`. Upload your CV as `cv.pdf` and set `cv: "cv.pdf"`. Anything left empty (`""`) is hidden on the page.

## Publishing on GitHub Pages

1. The repository must be named exactly `syed-tanzim-akhter.github.io` and set to public.
2. Upload these files to the root of the repository.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
4. The site appears at https://syed-tanzim-akhter.github.io after a minute or two.
