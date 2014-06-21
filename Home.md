[[json-fortran-logo-250px.png]]

**json-fortran** is a [JSON](http://json.org) API written in modern Fortran.  See the [main page](https://github.com/jacobwilliams/json-fortran) for more details.

According to the [JSON standard](http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-404.pdf) (ECMA-404):
> JSON is a lightweight, text-based, language-independent data interchange format. It was derived from the ECMAScript programming language, but is programming language independent. JSON defines a small set of structuring rules for the portable representation of structured data.

Fortran users may find JSON quite useful as a configuration file format.  Typically, large and complicated Fortran codes (say, in the fields of [climate modeling](http://www.marshallward.org/yaml-json-and-human-readable-configuration-files.html) or [trajectory optimization](http://www.nasa.gov/centers/johnson/copernicus/)) require data to be read from configuration files.  JSON has many advantages over a roll-your-own file format, or a Fortran namelist, namely:
  * It's a standard.
  * It's human-readable and human-editable.
  * API's exist for many other programming languages.