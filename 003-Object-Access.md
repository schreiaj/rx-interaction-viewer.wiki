### Object Access (003)

We've looped over an array of numbers. But how often do you just get an array of numbers? If it's all the time, you can stop reading, you have learned all the React you need. 


Good, still here? Now we're going to loop over an array of Objects. Update your render method to look like: 


```
render() {
	const humorousCities = [
		{id: 1, name:'Accident'},
		{id: 2, name:'Batman'},
		{id: 3, name:'Beaverlick'},
		{id: 4, name:'Flippin'},
		{id: 5, name:'Dog Patch'},
		{id: 6, name:'Embarass'}
	];
	return (
		<div>
			{humorousCities.map((city) => <div key={city.id}>{city.name}</div>)}
		</div>
	);
}
```

Yeah, you're writing javascript, you access the attributes like you would any other javascript. 