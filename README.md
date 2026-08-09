# Sip Explorer

A Glug port of [CARTO Voyager](https://github.com/CartoDB/basemap-styles) to Glug and Shortbread tiles.

![Map of Europe](/docs/demo-lowzoom.png)
![Street level map in London](/docs/demo-highzoom.png)

## Installing

Install
- Ruby
- spreet
- npx (or python -m http.server?)

## Building

Start by installing the ruby dependencies with

```sh
bundle install
```

Then build the style with
```sh
bundle exec glug explorer.glug > explorer.json
```

Then run a web server on port 8000 serving the current working directory. Any server will do, we're using the node module http-server as an example
```sh
npx http-server . -p 8000 --cors -c-1
```

Open [http://127.0.0.1:8000/explorer.html](http://127.0.0.1:8000/explorer.html) in a web browser.

## Roadmap

### 0.x - Feature parity

The goal of the 0.x series is to get full parity with the CARTO Voyager style. This includes:
- porting missing layers,
- moving from the hosted stylesheet,
- adjustments for layer differences in shortbread,
- replacing stops with linear interpolation, and
- splitting the style into multiple files.

### 1.x - Modernization

CARTO Voyager was written before the wide availability of data driven styles and more modern style writing techniques. There are many layer optimizations that can be done to reduce the layer count and improve performance. Most of the linear interpolations should be turned into power interpolations.

The goal of this stage is not to make cartographic changes.
