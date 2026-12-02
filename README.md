# Syed Tanzim Akhter — portfolio

Live at **https://syed-tanzim-akhter.github.io**

A plain HTML/CSS/JavaScript site with no build step, hosted free on GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site. All the content sits in one block near the top of the `<script>` section. |
| `fonts/` | Archivo and Source Serif 4, self-hosted so the site loads fast and works without Google Fonts. |
| `assets/` | Images: the cut-out portrait (`portrait.webp`), the original photo used for link previews (`photo.jpg`), and screenshots of any websites you add. |
| `papers/` | *(optional)* PDFs of papers you choose to publish. |
| `cv.pdf` | *(optional)* Your CV. |

## Updating the content

Open `index.html` on GitHub, click the pencil icon, and edit the block between
`YOUR CONTENT` and `PAGE BUILDING`. Then click **Commit changes**. The live site
updates within a minute or two.

**Add a report.** Copy one entry in `REPORTS` and change the fields:

```js
{
  course: "FIN303", area: "finance",
  title: "Report title",
  summary: "One or two sentences on what the report covers.",
  featured: 0, pdf: ""
},
```

- The course name is filled in automatically from `COURSES`.
- `area` is one of `finance`, `business`, `mis`, `other`. It decides which filter the report appears under.
- Set `featured` to any number to show it under *Report works*; use `0` or leave it out otherwise. Reports sort themselves: Finance first, then MIS, then other departments from the one with the most courses to the fewest, each from the 400s down to the 100s.
- To publish the PDF, upload it to a `papers/` folder and set `pdf: "papers/file-name.pdf"`.

**Experience, education and skills.** Edit `JOBS` (each job has a list of `points`), `COMPETITIONS`, `VOLUNTEERING`, `EDUCATION`, `HONOURS`, `CERTS` and `SKILLS`.

**Add a course.** Add a line to `COURSES`: `["FIN301", "Corporate Finance"],`. Courses are grouped by subject automatically from the code.

**Contact details and CV.** Edit `email`, `phone` and `linkedin` in `PROFILE`. Upload your CV as `cv.pdf` and set `cv: "cv.pdf"`. Anything left empty (`""`) is hidden on the page.

## Publishing on GitHub Pages

1. The repository must be named exactly `syed-tanzim-akhter.github.io` and set to public.
2. Upload these files to the root of the repository.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
4. The site appears at https://syed-tanzim-akhter.github.io after a minute or two.
