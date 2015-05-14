```
namespace lambda_options
{
	template <typename Char>
	class Keyword {
	public:
		Keyword ();
		explicit Keyword (String const & name1);
		Keyword (String const & name1, String const & name2);

		Keyword & Name (String const & name);
		Keyword & ExactName (String const & exactName);
		Keyword & Text (String const & text);
		Keyword & ArgText (String const & argText);
		Keyword & HelpGroup (String const & helpGroup);

	public:
		std::vector<String> names;      // Subject to KeywordStyle
		std::vector<String> exactNames; // Not subject to KeywordStyle
		String text;                    // For Options<Char>::HelpDescription
		String argText;                 // For Options<Char>::HelpDescription
		String helpGroup;               // For Options<Char>::HelpDescription
	};
}
```

* See also: [`KeywordStyle`](KeywordStyle)
* See also: [`Options<Char>::HelpDescription`](Options#string-optionscharhelpdescription--const)
