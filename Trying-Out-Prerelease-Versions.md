When addressing a reported issue with a pull request, the feature is usually not immediately merged into `main` and released to npm. Instead, it will be bundled with a few other fixes and improvements and released in a timely manner.

If you want to check out these fixes beforehand, you can use a local installation of cds-typer in your project:

```sh
git clone https://github.com/cap-js/cds-typer 
cds cds-typer
git checkout <name of the branch containing the fix>
npm link
cds <location of your node project>
npm link @cap-js/cds-typer
```

This will use the locally checked out version of cds-typer in your project.

Calling `npm install` in your repository again will remove that link again and install cds-typer from npm again.