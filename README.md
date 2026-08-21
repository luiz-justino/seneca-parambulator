![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js](http://senecajs.org) plugin

# @seneca/parambulator

[![npm version](https://img.shields.io/npm/v/seneca-parambulator.svg)](https://npmjs.com/package/seneca-parambulator)
[![build](https://github.com/senecajs/seneca-parambulator/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/seneca-parambulator/actions/workflows/build.yml)
[![Known Vulnerabilities](https://snyk.io/test/github/senecajs/seneca-parambulator/badge.svg)](https://snyk.io/test/github/senecajs/seneca-parambulator)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

Validates Seneca action messages using the [parambulator](https://github.com/rjrodger/parambulator) schema validation library.

## Install

This plugin is included by default in Seneca 2.x. For Seneca 3.x and above:

```sh
npm install seneca-parambulator
```

## Quick Example

```js
require('seneca')()
  .use('seneca-parambulator')
```

You can validate action messages by providing parambulator rules as part of the action definition:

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
  .act('a:1')     // invalid as no b value
```

Any properties in the action pattern that are not constants are interpreted as parambulator rules.

## More Examples

See [test/](test/) for more usage examples.

## Motivation

Provides parameter validation for Seneca action messages. This plugin lets you define validation rules directly in the action pattern, keeping validation close to the action definition.

## Support

If you're using this module and need help, you can:

- Post a [github issue](https://github.com/senecajs/seneca-parambulator/issues)
- Tweet to [@senecajs](http://twitter.com/senecajs)
- Ask on the [Gitter](https://gitter.im/senecajs/seneca)

## API

Validation rules are defined inline in the action pattern using [parambulator](https://github.com/rjrodger/parambulator) syntax:

```js
seneca.add(
  {
    role: 'foo',
    cmd: 'bar',
    name: {required$: true, string$: true}
  },
  function (msg, done) {
    done(null, {result: msg.name})
  }
)
```

## Contributing

The [Senecajs org](https://github.com/senecajs/) encourages open participation. If you feel you can help in any way, be it with documentation, examples, extra testing, or new features please get in touch.

## Background

Part of the [Senecajs org](https://github.com/senecajs/). This plugin is based on the [parambulator](https://github.com/rjrodger/parambulator) validation library by Richard Rodger.
