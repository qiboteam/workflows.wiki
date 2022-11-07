Useful links and resources to create the publishing workflow.

We are going to use the new publishing source feature, instead of committing to the repository:
- **motivation**: it is cleaner to keep generated code out of the Git repository (and the website is generated)
- https://github.blog/changelog/2022-07-27-github-pages-custom-github-actions-workflows-beta/
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## First stage: publish sphinx documentation

The first request of Stefano was to just publish Sphinx docs on GH Pages, and not to publish directly in the website, i.e. all-in-one.
So, we'll need two separate workflows at this stage:
1. publish sphinx docs
2. publish the Matteo's Next.js website

You can do both of them similarly:
- for Matteo's website, there is a starter workflow explicitly [for Next.js](https://github.com/actions/starter-workflows/blob/main/pages/nextjs.yml), so copy that one, checking out [Matteo's repo](https://github.com/qibogang/lorefais-app)
  - it can be further simplified, e.g. we don't need to detect which package manager to use, but choose one.
  - I'd propose `pnpm`, but for the time being Matteo was using `npm`, and then `yarn`. So if he confirms we stick to `yarn`, and maybe later upgrade
- for Sphinx: you can truncate the initial part of the job (the one generating the Next.js site), and replace with Sphinx instructions - the rest is the same

More info on the actions:
- [configure-pages](https://github.com/actions/configure-pages) is extracting some configurations useful for the other actions, but from the framework config files in the repo: it will work for Next.js, it won't for Sphinx (for which we will configure manually)
- [upload-pages-artifact](https://github.com/actions/upload-pages-artifact) is the specialized version of [upload-artifact](https://github.com/actions/upload-artifact), that allows to upload some files/folders from the workflow, to later download and analyze them; on top of the ancestor, it is packaging the content in a suitable way for GH Pages
- [deploy-pages](https://github.com/actions/deploy-pages) is the actual one finally publishing the website

## Second stage: improvements

We can refine the workflows, e.g. saving some time for the objects that are not modified (this will allow scaling better afterwards, when we will compile multiple versions/repos together).

The action to use is [cache](https://github.com/actions/cache).

An example is available in the (partially broken) Qibo Gang website: https://github.com/qibogang/qibogang.github.io/actions/runs/3344234234/workflow

> **Note**
> Speaking of: I would replace that broken website with Matteo's website as soon as possible, and I would also run the workflow from there, such that we can really use as an experimental sandbox for `qiboteam` (but the workflows I'd keep in this repo, we simply need to call from that repo with [Reusable Workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows))

## Third stage: multiple versions

Let's start compiling on tags, and deploy at scoped paths (with tag version), e.g. https://qibogang.github.io/qibolab/v4.2.0, such that we can start linking multiple versions on Matteo's website.

## Fourth stage: integrate better

At some point, possibly in many months, I'd start:
- adapting a Sphinx theme to Matteo's theme (so including the navbar/footer in the theme itself, discarding iframes), possibly reusing the components somehow (we could include React in the theme, and add a package.json with the dependency on a `@qibo/theme` or `@qibo/components` package)
- possibly compile current version (stable & dev) in the website itself, to get even smoother navigation
  - for this we'd probably like to actually compile Sphinx without a theme, and style from the Next.js side; we need Sphinx for extracting the docstrings, but we want to transform everything else in the compilation
  - however, this is very later to come