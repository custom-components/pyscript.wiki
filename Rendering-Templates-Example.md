The following example shows how to render a template and play the result via the [TTS Integration](https://www.home-assistant.io/integrations/tts/).
You will need to set ```hass_is_global: true``` in your pyscript configuration.

Please check the [related Home Assistant documentation](https://www.home-assistant.io/docs/configuration/templating/) for information on how to use templates.

```python
from homeassistant.helpers.template import Template
def render_template(template, **kwargs):
    tpl = Template(template, hass)
    return str(tpl.async_render(kwargs))

def say_weather():
    message = render_template("Hello! It is {{ states('weather.home') }}!")
    tts.google_translate_say(message=message)
```