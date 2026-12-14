# Adam Moujan · Portfolio

A static site (HTML, CSS and JavaScript in one file). It needs no build step and no framework.

## Files

- `index.html`: the whole site, including the French and English text
- `Adam_Moujan_CV.pdf`: the CV linked from the "Télécharger mon CV" buttons and the `cv` terminal command
- `favicon.svg`: the tab icon

## Deploy on Vercel

**Option 1: through GitHub (recommended, so every change redeploys automatically)**

1. Create a new GitHub repository and upload these files to it.
2. Go to vercel.com/new and import the repository.
3. Leave the framework preset on "Other", with no build command and no output directory.
4. Click Deploy.

**Option 2: from your computer, with the Vercel CLI**

```
npm i -g vercel
cd portfolio-adam-moujan
vercel
```

Then run `vercel --prod` to publish to your production address.

## Updating the content

- **CV:** replace `Adam_Moujan_CV.pdf` with a new file of the same name.
- **Text:** all the content is in the `DATA` and `T` objects near the top of the `<script>` block in `index.html`. Each has a `fr` and an `en` version, so change both.
