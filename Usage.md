This works for any situation.

`var urlPicker = slide.GetValue<UrlPicker.Umbraco.Models.UrlPicker>("link");`

    `if(urlPicker != null && !string.IsNullOrWhiteSpace(urlPicker.Name))`
    `{`
         `<p><a href="@urlPicker.Url">@urlPicker.Name</a></p>`
    `}`

https://github.com/imulus/uWestFest/issues/13