![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# seneca-parambulator

[![npm version](https://img.shields.io/npm/v/seneca-parambulator.svg)](https://npmjs.com/package/seneca-parambulator)
[![build](https://github.com/senecajs/seneca-parambulator/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-parambulator/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-parambulator/badge.svg)](https://snyk.io/test/github/senecajs/seneca-parambulator)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|
This plugin is included by default in Seneca 2.x.
This is needed only for Seneca 3.x and above.
```sh
npm install seneca-parambulator
```
And in your code:
```js
require('seneca')()
  .use('parambulator')
```
```js
require('seneca')()
  .use('seneca-parambulator')
```
See [test/](test/) for usage examples.
Validates Seneca action messages using the parambulator schema validation library.
If you're using this module and need help, you can:
- Post a [github issue][]
- Tweet to [@senecajs][]
You can validate action messages by providing
[parambulator](https://github.com/senecajs/seneca-parambulator) rules as part of the
action definition.
```js
require('seneca')
    .use('parambulator') // not needed if Seneca 2.x
    .add(
      {
        a: 1,
        b: {required$: true}
      },
      function (msg, done) {
        done(null, {c: msg.b})
      })
    .act('a:1,b:2') // valid
    .act('a:1') // invalid as no b value
```
Any properties in the action pattern that are not constants are
interpreted as_ parambulator_ rules.
The [Senecajs org][] encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.
```sh
npm run test
```
Uses [parambulator](https://github.com/rjrodger/parambulator) for schema validation.

## Install

```sh
npm install seneca-parambulator
```

## Quick Example

```js
require('seneca')()
  .use('seneca-parambulator')
```

## More Examples

See [test/](test/) for more usage examples.

## Motivation

Validates Seneca action messages using the parambulator schema validation library.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-parambulator/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

You can validate action messages by providing
[parambulator](https://github.com/senecajs/seneca-parambulator) rules as part of the
action definition.

```js
require('seneca')
    .use('parambulator') // not needed if Seneca 2.x
    .add(
      {
        a: 1,
        b: {required$: true}
      },
      function (msg, done) {
        done(null, {c: msg.b})
      })
    .act('a:1,b:2') // valid
    .act('a:1') // invalid as no b value
```

Any properties in the action pattern that are not constants are
interpreted as_ parambulator_ rules.

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

## Background

Uses [parambulator](https://github.com/rjrodger/parambulator) for schema validation.

[![npm version][npm-badge]][npm-url]
[![Dependency Status][david-badge]][david-url]
[![Build Status][travis-badge]][travis-url]
[![Gitter][gitter-badge]][gitter-url]
[parambulator](https://github.com/senecajs/seneca-parambulator) rules as part of the
[Senecajs org]: https://github.com/senecajs/
[Seneca.js]: https://www.npmjs.com/package/seneca
[@senecajs]: http://twitter.com/senecajs
[senecajs.org]: http://senecajs.org/
[github issue]: https://github.com/senecajs/seneca-parambulator/issues
