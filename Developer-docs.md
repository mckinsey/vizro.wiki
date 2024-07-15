These are things which are useful to refer back to. At some point in the future they might make their way into a proper docs page on RTD. These notes can be rough and might not always be up to date. If it's a quick answer then put it inline here; if it's a longer read then just link to it.

***

# Technical

## How to run a Vizro app

_Source: https://github.com/mckinsey/vizro/pull/580_

**Development**

`Vizro().build(dashboard).run()` and then `python app.py`, which is what we do across our docs. This only works while you're developing but I like recommending it as the first port of call for users because it's simple, quick and easy, like Vizro should be. There's no need to define `app`.

**Deployment**

```
app = Vizro().build(dashboard)

# If you also want it to run during development with python app.py you also need this:
if __name__ == "__main__":
    app.run()
```
and then e.g. `gunicorn app:app`. **The key change of this PR is that in this context there's no longer any need to define `server = app.dash.server`** (although that will still work).

The integration tests in this repo do something a bit different but that's just due to some technicalities of how they run and so don't show a generally recommended pattern.

## Link to a page, use an asset
_Source: https://github.com/mckinsey/vizro/pull/151_

Here's the rules for how we should write code so that paths are always correctly formed:
- always use `dash.get_relative_path` to link to pages with `href` (see `_make_page_404_layout` example link)
- always use `dash.get_relative_path(f"/{STATIC_URL_PREFIX}/..")` to refer to built-in assets in the `static` folder (see `_make_page_404_layout` example `html.Img`)
- always use `dash.get_asset_url` to refer to things in the user `assets` folder, e.g. the logo is done this way

## `html.Div(hidden=True)` vs. `None`

_Source: https://github.com/mckinsey/vizro/pull/188_

* prefer to use `None` over `html.Div(hidden=True)` in the case that we don't need to refer to the element in any way (basically whenever you don't set an `id`). e.g. `html.P(self.title) if self.title else None`
* prefer to use `html.Div(hidden=True)` over `None` in the case that we do need to refer to the element (basically when you do set an `id`). e.g. `html.Div(hidden=True, id="nav_panel_outer")`. Generally these can be identified by the fact that `build` return values have a type like `_NavBuildType`
* prefer to use `""` as default value for optional fields which are `str`. These fields do not need to accept `None` values at all

# `CapturedCallable` attributes
_Source: https://github.com/mckinsey/vizro/pull/367#issuecomment-1994052080_

when it comes to using `CapturedCallable` we should always prefer to use the highest-level interface possible to avoid delving into private/protected things. There's basically three categories of attributes here:
* dunder attributes like `__call__` and `__getitem__`: these are the main point of entry to any callers and should be used wherever possible
* protected attributes like `_function` and `_arguments`: ok to use if needed but will be removed or made into proper public things in due course, so put some thought into exactly what you're trying to do and whether you really need to use them or if you can already achieve it just with dunder attributes
* private attributes like `__arguments`: you should never need to use these

# `assert_component_equal`

See https://github.com/mckinsey/vizro/pull/195.

***

# Process