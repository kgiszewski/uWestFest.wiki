# Using in Razor without ModelsBuilder (property alias "widgetLink") for a single mode picker

	@using UrlPicker.Umbraco.Models
	@if (Model.Content.HasValue("widgetLink"))
	{
		var widgetLink = Model.Content.GetPropertyValue<UrlPicker>("widgetLink");
		var linkTarget = widgetLink.Meta.NewWindow ? "_blank" : null;
		var linkUrl = widgetLink.Url;
		var linkText = widgetLink.Meta.Title;

		if (widgetLink.Type == UrlPicker.UrlPickerTypes.Url)
		{
			if (!string.IsNullOrEmpty(linkUrl) && !(linkUrl.StartsWith("http://") && !(linkUrl.StartsWith("https://"))))
			{
				linkUrl = "http://" + linkUrl;
			}
		}

		if (!string.IsNullOrEmpty(linkUrl))
		{
			<a href="@linkUrl" target="@linkTarget">@linkText</a>
		}
	}

# Using in Razor with ModelsBuilder (property alias "widgetLink") for a single mode picker

	@if (Model.Content.WidgetLink != null)
	{
		var linkTarget = Model.Content.WidgetLink.Meta.NewWindow ? "_blank" : null;
		var linkUrl = Model.Content.WidgetLink.Url;

		if (Model.Content.WidgetLink.Type == UrlPicker.UrlPickerTypes.Url)
		{
			if (!string.IsNullOrEmpty(linkUrl) && !(linkUrl.StartsWith("http://") && !(linkUrl.StartsWith("https://"))))
			{
				linkUrl = "http://" + linkUrl;
			}
		}

		if (!string.IsNullOrEmpty(linkUrl))
		{
			<a href="@linkUrl" target="@linkTarget">@Model.Content.WidgetLink.Meta.Title</a>
		}
	}