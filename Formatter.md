OXVG can be used as a formatter for SVG documents.

# Usage

The formatter is essentially an alias for `oxvg optimise` but with sensible options and default for the purpose of formatting.

View the [optimiser documentation](https://github.com/noahbald/oxvg/wiki/Optimiser) for more detailed usage information.

```sh
# Formatting a file with default options
cat my-file.svg | oxvg format > my-file-formatted.svg
# Is equivalent to the following
cat my-file.svg | oxvg optimise --extends none --pretty 4 --config ./empty-config.json > my-file-formatted.svg
```