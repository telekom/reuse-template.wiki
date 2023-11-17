# How to use this template repository

_[If you are a DT Employee]_ Get in touch with the Deutsche Telekom **OSPO** to start the workflow to get a repository for your project.

## Prepare Information on GitHub

1. In the **GitHub Web Interface**, on the _right side_, update the **"About**" to describe your project.

## Complete the Readme 

1. **Clone** your repository, it will contain the files of this repository.
2. Update the **title** of the **README.md** to your project's title.
3. Update the **"About"** section of the **README.md** to describe your project and add installation, deployment information and documentation.
    - If you have a readme already prepared you can simply replace this section with your existing content. 
    - Just make sure to keep the other sections of this template at the bottom of the resulting file! 

## Add your code 

1. Add your code to the repository, ensuring not to overwrite any existing files. 
2. Make sure to keep merge your .gitignore with the existing file - it comes with pre-set license information. You can simply append your .gitignore to it.

## Set up the license information

The license information is provided based on the REUSE standard, See https://github.com/telekom/reuse-template#reuse for more info on REUSE.

> In most cases the license for code will be `Apache-2.0` and for assets and documentation `CC-BY-4.0`.    
> Please talk to the OSPO in case you have not received guidance on license choices for your project yet.
 
1. If not already done, **clone** your repository.
2. In the cloned directory, run `pipx run reuse init` and provide the requested information. 
    - You can skip the license question with ENTER, as the licenses will be handled below.
      - If you know which licenses will be used you can of course already enter them.
    - The internet address of your project will be the GitHub repository URL, unless you have a separate website.
    - The name of the maintainer can be "Deutsche Telekom AG".
    - The e-mail of the maintainer can be "opensource@telekom.de".
7. Add your code.
8. Run `pipx reuse annotate ...` to add Copyright and license statements to all files.
   - See https://github.com/telekom/reuse-template#reuse for an example.
   - To initialize single files use `pipx run reuse annotate -c="Deutsche Telekom AG" -l="<LICENSE-SPDX-IDENTIFIER>" <file>`.
   - To initialize whole directories you can use `pipx run reuse annotate -c "Deutsche Telekom AG" -l "<SPDX-LICENSE-ID>" --recursive --skip-existing ./`. 
     - **BEWARE**: Use the right path, `./` is not always what you need! If your assets are under a different license than your code, you need to perform one run on e.g. `./src` and one on e.g. `./resources`.
     - **BEWARE**: Replace the <SPDX-LICENSE-ID> with the appropriate real license ID (see https://spdx.org/licenses/ for options), e.g. `Apache-2.0` or `CC-BY-4.0`
8. Run `pipx run reuse download --all` to make sure license text is placed in the `./LICENSES/` directory.
9. Run `pipx run reuse lint` to verify the project is REUSE compliant.

# How to keep the repository compliant

1. By default the reuse compliance check GitHub action runs on each push and PR to tell you the status. Feel free to modify this to your needs, but the `main` branch should always stay compliant. 
2. When adding new files `pipx reuse annotate ...` needs to be run on the files to add the copyright and license.
   - e.g. `pipx run reuse annotate -c "Deutsche Telekom AG" -l "Apache-2.0" <mynewfile>` will add copyright for DT AG for the current year and set the license to Apache 2.0.
3. Despite the GitHub action it is good practice to run `pipx run reuse lint` before committing new files to verify none are missing licensing information.
   - You can use a pre-commit hook to automate this: https://reuse.software/dev/#pre-commit-hook.
4. Note: It is not necessary to update the copyright year in files, however it is recommended to do so if major changes were made since the last year shown in the copyright line.
   - You can either simply run `pipx run reuse annotate -c "<copyright holder>" -l "<license>" <myfile>` again, which will add a new copyright line for the new year.
   - or manually change e.g. "2021" to "2021-2023" in the existing line. 




