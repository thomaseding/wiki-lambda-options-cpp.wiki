```
namespace lambda_options
{
	enum class MatchFlags : size_t {
		Empty              = 0,
		IgnoreAsciiCase    = 1 << 0,
		RelaxedDashes      = 1 << 1,
		RelaxedUnderscores = 1 << 2,
		GnuShortGrouping   = 1 << 3,

		Default = GnuShortGrouping
	};

	MatchFlags operator& (MatchFlags a, MatchFlags b);
	MatchFlags operator| (MatchFlags a, MatchFlags b);
}
```

See also: [`OptionsConfig`](OptionsConfig)