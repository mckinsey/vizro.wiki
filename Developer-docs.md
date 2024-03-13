These are things which are useful to refer back to. At some point in the future they might make their way into a proper docs page on RTD. These notes can be rough and might not always be up to date. If it's a quick answer then put it inline here; if it's a longer read then just link to it.

### How do I link to a page or use an asset?
_Source: https://github.com/mckinsey/vizro/pull/151_

Here's the rules for how we should write code so that paths are always correctly formed:
- always use `dash.get_relative_path` to link to pages with `href` (see `_make_page_404_layout` example link)
- always use `dash.get_relative_path(f"/{STATIC_URL_PREFIX}/..")` to refer to built-in assets in the `static` folder (see `_make_page_404_layout` example `html.Img`)
- always use `dash.get_asset_url` to refer to things in the user `assets` folder (we don't have any examples of this at the moment outside docs)

## Should I make my `html.Div(hidden=True)` or use `None`?

_Source: https://github.com/mckinsey/vizro/pull/188_

* prefer to use `None` over `html.Div(hidden=True)` in the case that we don't need to refer to the element in any way (basically whenever you don't set an `id`). e.g. `html.P(self.title) if self.title else None`
* prefer to use `html.Div(hidden=True)` over `None` in the case that we do need to refer to the element (basically when you do set an `id`). e.g. `html.Div(hidden=True, id="nav_panel_outer")`. Generally these can be identified by the fact that `build` return values have a type like `_NavBuildType`
* prefer to use `""` as default value for optional fields which are `str`. These fields do not need to accept `None` values at all

# Which attributes of `CapturedCallable` should I use?
_Source: https://github.com/mckinsey/vizro/pull/367#issuecomment-1994052080._

when it comes to using `CapturedCallable` we should always prefer to use the highest-level interface possible to avoid delving into private/protected things. There's basically three categories of attributes here:
* dunder attributes like `__call__` and `__getitem__`: these are the main point of entry to any callers and should be used wherever possible
* protected attributes like `_function` and `_arguments`: ok to use if needed but will be removed or made into proper public things in due course, so put some thought into exactly what you're trying to do and whether you really need to use them or if you can already achieve it just with dunder attributes
* private attributes like `__arguments`: you should never need to use these

## How do I use `assert_component_equal`?

See https://github.com/mckinsey/vizro/pull/195.