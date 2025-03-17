## How should types of Vizro pydantic models and the Vizro schema work and/or be interpreted.

This question was posed and discussed in [a PR that introduces the `vm.Title` model](https://github.com/mckinsey/vizro/pull/1053#discussion_r1993839733) as a way to have an icon next to a title. The example, and the question discussed (and thus reused below) is whether a model like `vm.Dashboard` should have a field `title: Union[str,vm.Title]` or `title: vm.Title` and how `before` and `after` validators are allowed to coerce types. And how this would affect the Vizro schema

### Summary (valid choices)
- `title = Annotated[vm.Title, BeforeValidator(convert_str,json_schema_input_type=Union[str,vm.Title]),Field("Foo",description="bar")` (with downside of being less clear to developers)
- `title = Annotated[Union[str,vm.Title],Field("Foo",description="bar")` (and we need to deal with the true consequences, ie that e.g.`vm.Dashboard.title` can be both, `str` and `vm.Title`)

### Long answer

Ultimately I think we should follow pydantic, and they say here https://docs.pydantic.dev/latest/concepts/models/#the-long-version:
> In essence, Pydantic's primary goal is to assure that the resulting structure post-processing (termed "validation") precisely conforms to the applied type hints.

We definitely do not always obey this, but I think eventually we should. In the ideal case, our type hint in the above example would be `vm.Title` and this alone, and the user would need to configure this. This raises 2 important points:

1. If the user is allowed to configure additional types?

In our context this would be the `str` - so what if we want to allow `Union[str,vm.Title]` (but ultimately convert to `vm.Title`) as input. I think the answer is given here: https://docs.pydantic.dev/latest/concepts/validators/#json-schema-and-field-validators

> While the type hint for value is str, the cast_ints validator also allows integers. To specify the correct input type, the json_schema_input_type argument can be provided:

```python
  from typing import Any, Union
  
  from pydantic import BaseModel, field_validator
  
  
  class Model(BaseModel):
      value: str
  
      @field_validator(
          'value', mode='before', json_schema_input_type=Union[int, str]
      )
      @classmethod
      def cast_ints(cls, value: Any) -> Any:
          if isinstance(value, int):
              return str(value)
          else:
              return value
  
  
  print(Model.model_json_schema()['properties']['value'])
  #> {'anyOf': [{'type': 'integer'}, {'type': 'string'}], 'title': 'Value'}
```

So in our example, what we really should be doing is keeping the type hint at `vm.Title`, but having `json_schema_input_type=Union[str,vm.Title]`.

Beware this is for `before` validators, `after` validators are a different story again. While pydantic recommends the above, I am not sure this is so good in our case. We are (atm) not working so much with json and json schema, and our models are the main configuration way, so I am not sure what the `vm.Title` type hint would do with a different json schema input thing? Would IDE's know about this and the fact that `str` is also allowed? (Edit: see answer further below) I don't think so... Vizro-AI would would be happy though, and so would a schema based GUI.

For `after` validators, there are some strong opinions flying about from the maestro himself - it "breaks type hints": https://github.com/pydantic/pydantic/discussions/3997#discussioncomment-3099169. I think we are doing this precise thing a fair bit lol. I agree with him actually, although of course our models are not really consumed much by anyone but us (and maybe vizro-ai) so it's not so problematic - except for the actions chain (see below)

2. What if the final type is not a subset of the input type (think for above example of just `json_schema_input_type=str`) or even worse if the coerced type is not even public (think of the actions chain in the case of `after` validators).

The is problematic for the reasons described above, but it also concretely affects some of our code: `to_python`. We fixed it for the actions chain, but in essence the model you would serialize contains things that you can't re-instantiate the model with. Not fun.

In the `str` example, this could be hacked in the `before` validator passing through any received `vm.Title`, but it's very ugly. In the case of the actions chain this would fail unless we hacked serialization (which we did).



#### What we should definitely avoid:
- `AfterValidators` that convert into things that are not public
- `BeforeValidators` that convert into things that are not in JSON schema

#### Additional comments
- It has always been our intention to, wherever practical, follow the pydantic guidance that the type hint guarantees the coerced type. Just to understand, the problem you point with doing title: Title is that IDEs/mypy don't like it if you then specified title as a str? This is indeed quite annoying and I don't think there's much we can do about it, but let's double check with a search because surely (hopefully) someone must have wondered about this before (?). e.g. would this help? https://docs.pydantic.dev/latest/integrations/mypy/#init_typed
- The other problem I foresee with this is that if and when we generate API docs automatically, it's slightly confusing because the the API docs here would give vm.Title without mentioning str, even though str is actually the most common user input. That's not a huge problem though so long as we explain it, especially since most of our narrative docs examples will make it clear that title can be a string because that's what we'll do 99% of the time.
- It looks like without additional config, PyLance in VS code at least complains about a `str` when it's not part of the field. Code for the screenshot below:
![Screenshot 2025-03-17 at 15 03 01](https://github.com/user-attachments/assets/1424b428-4748-485c-a963-af9a62f18706)
```python
import json
from typing import Annotated, Any, Optional, Union

from pydantic import BaseModel, BeforeValidator


class Title(BaseModel):
    text: str
    icon: Optional[str] = None


def convert_to_title(v: Any) -> Title:
    if isinstance(v, str):
        return Title(text=v)
    return v


class User(BaseModel):
    title: Annotated[
        Title,
        BeforeValidator(convert_to_title, json_schema_input_type=Union[str, Title]),
    ]


foo = User(title="Foo")
print(foo.model_dump_json())

bar = User(title=Title(text="Bar", icon="👋"))
print(bar.model_dump_json())

print(json.dumps(foo.model_json_schema(), indent=2))
```

