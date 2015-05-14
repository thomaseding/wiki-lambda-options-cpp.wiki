```
namespace lambda_options
{
	class OptionsConfig {
	public:
		OptionsConfig ()
			: keywordStyle(KeywordStyle::Default)
			, matchFlags(MatchFlags::Default)
		{}

	public:
		KeywordStyle keywordStyle;
		MatchFlags matchFlags;
	};
}
```

* See also: [`KeywordStyle`](KeywordStyle)
* See also: [`MatchFlags`](MatchFlags)
* See also: [`Options<Char>::Options`](Options#optionscharoptions-optionsconfig-const--config)