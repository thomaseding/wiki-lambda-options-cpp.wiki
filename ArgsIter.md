```
namespace lambda_options
{
	template <typename Char = char>
	class ArgsIter {
	public:
		typedef std::basic_string<Char> String;

		String const & operator* () const;

		String const * operator-> () const;

		size_t Index () const;

		ArgsIter & operator++ ();
		ArgsIter operator++ (int);

		bool operator== (ArgsIter const & other) const;
		bool operator!= (ArgsIter const & other) const;
		bool operator< (ArgsIter const & other) const;
		bool operator> (ArgsIter const & other) const;
		bool operator<= (ArgsIter const & other) const;
		bool operator>= (ArgsIter const & other) const;
	};
}
```

* See also: [`ParseState<Char>`](ParseState)