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

## `CapturedCallable` attributes
_Source: https://github.com/mckinsey/vizro/pull/367#issuecomment-1994052080_

when it comes to using `CapturedCallable` we should always prefer to use the highest-level interface possible to avoid delving into private/protected things. There's basically three categories of attributes here:
* dunder attributes like `__call__` and `__getitem__`: these are the main point of entry to any callers and should be used wherever possible
* protected attributes like `_function` and `_arguments`: ok to use if needed but will be removed or made into proper public things in due course, so put some thought into exactly what you're trying to do and whether you really need to use them or if you can already achieve it just with dunder attributes
* private attributes like `__arguments`: you should never need to use these

## `assert_component_equal`

See https://github.com/mckinsey/vizro/pull/195.

***

# Process

We follow [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow). In short:
* `main` is the only long-lived branch and is always in a releasable state
* `main` is a protected branch and cannot be committed to directly
* contributions to `main` must go through a PR process
* contributions must be up to date with `main` before merging
* PRs are merged using _Squash and merge_

To keep your PR in sync with `main` you can use [rebase or merge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/keeping-your-pull-request-in-sync-with-the-base-branch). There are pros and cons to each method, but basically the decision process is this: ask yourself "do I understand what update by rebase does and think it's a good idea to use it here?". If yes, then do it. If no, then update by merge instead. So if in doubt, just use merge (the default).

You should **try to avoid long-lived** PRs. Tips to achieve this:
* keep code changes small. As a very general rule, it's better to have two small PRs rather than one big one. Consider [basing one feature off another](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches#working-with-branches) to break your work down into more manageable chunks
* make reviewers' lives easy, e.g. with a clear PR description, clean commit history (e.g. use rebase if you understand it), instructions on how to review
* reviewers should try to review quickly (e.g. within a day). PR authors should remind reviewers if required
* several long conversations on PRs and multiple rounds of reviewing can be slow and hard to follow. Consider just talking directly to the PR reviewers
* for complex changes, raise a draft PR early for visibility of your work and to get initial comments and feedback. Talk to PR reviewers and other developers before and while you do the work rather than just waiting for a single "big bang" review when it's complete
* merge a feature that's work in progress (e.g. code without tests) but keep it private (use `_`) and undocumented. This is effectively a _feature flag_ that allows an incomplete feature to be present in the codebase without being visible to users. Only do this sparingly or things get confusing though

Sometimes it's impossible to avoid long-lived PRs, e.g. for some big new features, large refactoring work, etc. This is ok. It just shouldn't be the norm.

For `main` to be in a state that's always releasable, it is vital to understand:
> The source of truth for when something is released is the changelog.

What this means is that WIP code **should not** have entries in the changelog in `main`. If 

all PRs that merge _public_ code to `main` should have:
* changelog entry if applicable
* docs if applicable
* tests if applicable

Even though we should try to avoid it, it is possible to release a feature with minimal docs/tests and then improve them in future releases. But if a feature doesn't exist in the changelog then it doesn't really exist.

Not public until it's in changelog/docs.
Ulimtealy API defined by docs, not `_`

What does it mean for a feature to be complete and ready to release?

When stuff becomes public, need changelog, docs (even if minimal). Tests ideally but can be decided on case by case basis.