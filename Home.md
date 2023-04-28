# How to use this template repository

1. _[If you are a DT Employee]_ Get in touch with the Deutsche Telekom **OSPO** to start the workflow to get a repository for your project.
2. **Clone** your repository, it will contain the files of this repository.
3. Update the **title** of the **README.md** to your project's title.
4. Update the **"About"** section of the **README.md** to describe your project and add installation, deployment information and documentation.
5. In the **GitHub Web Interface**, on the _right side_, update the **"About**" to describe your project.
5. Run `pipx reuse init` (See https://github.com/telekom/reuse-template#reuse for more info on REUSE) and provide the requested information. 
6. Add your code.
7. Run `pipx reuse annotate ...` (See https://github.com/telekom/reuse-template#reuse for an example) to add Copyright and license statements to all files.
   - For the inital run `pipx run reuse annotate -c "Deutsche Telekom AG" -l "<SPDX-LICENSE-ID>" --recursive --skip-existing ./` might be a good choice.
   - **BEWARE**: Replace the <SPDX-LICENSE-ID> with the appropriate real license ID (see https://spdx.org/licenses/ for options).
   - **BEWARE**: Use the right path! If your assets are under a different license than your code, you might want to do one run on `./src` and one on e.g. `./resources`.
8. Run `pipx reuse lint` to verify the project is REUSE compliant.



