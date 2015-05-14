```
namespace lambda_options
{
	template <typename T>
	class Maybe {
	public:
		Maybe ();

		bool HasValidObject () const;

		T & Get ();

		T & operator* ();

		T * operator-> ();
	};
}
```

* See also: [`Parse<Char, T>`](Parse)


If `HasValidObject()` is true, the realized `T` object will de deconstructed when the `Maybe<T>` object is destructed.