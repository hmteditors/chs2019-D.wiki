# Get Ready to Validate

- Do some work
- Follow the instructions [here](https://github.com/hmteditors/chs2019-B/wiki/The-Docker-Cycle) to start up Docker. Those instructions end with…
- `cd chs2019-B`

# Validate

- `sbt console`
- `:load scripts/mom2019.sc` (**Note** the leading colon!)
- `validate("validate("urn:cite2:hmt:e3.v1:E3_224v")` (Where the URN is the *third* column of a DSE record, which might be found in, *e.g.*, `~/Desktop/hmt-work/chs2019-B/dse/e3_iliad_dse.cex`.)

# See Results

The results of validation are in `~/Desktop/hmt-work/chs2018-B/validation`. In Atom, you can call up one of those Markdown files (they end in `.md`), click anywhere in the file, and type Control+Shift+M to see the page renders as pretty HTML with images.

# Validate a Second Time

Still in `sbt console`…

- `:reset`
- `:load scripts/mom2019.sc`
- `validate("validate("urn:cite2:hmt:e3.v1:E3_224v")`

# Quit SBT

- `:quit`

**Always remember that you can use the up-arrow in the terminal to go back to previously typed commands!**
