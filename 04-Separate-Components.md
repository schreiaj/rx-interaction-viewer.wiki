### Separate Components (004)

Since this is supposed to be related to medicine we're going to swap out the humorous city names (those are all real by the way) for some medicines. The JSON structure is being pulled from [rxnav.nlm.nh.gov/REST/drugs.json](rxnav.nlm.nh.gov/REST/drugs.json) 

```
const medicines = [
          {
            "rxcui": "1114470",
            "name": "Nitroglycerin 0.004 MG\/MG Rectal Ointment [Rectiv]",
            "synonym": "Rectiv 0.4 % Topical Ointment",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C3162596"
          },
          {
            "rxcui": "201410",
            "name": "Nitroglycerin 1 MG\/ML Injectable Solution [Nitronal]",
            "synonym": "Nitronal 1 MG\/ML Injectable Solution",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697969"
          },
          {
            "rxcui": "207273",
            "name": "Nitroglycerin 0.02 MG\/MG Topical Ointment [Nitro-Bid]",
            "synonym": "Nitro-Bid 2 % Topical Ointment",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708582"
          },
          {
            "rxcui": "207275",
            "name": "Nitroglycerin 0.02 MG\/MG Topical Ointment [Nitrol]",
            "synonym": "Nitrol 2 % Topical Ointment",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708584"
          },
          {
            "rxcui": "207331",
            "name": "Nitroglycerin 0.3 MG Sublingual Tablet [Nitrostat]",
            "synonym": "Nitrostat 0.3 MG Sublingual Tablet",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708654"
          },
          {
            "rxcui": "207346",
            "name": "Nitroglycerin 0.4 MG Sublingual Tablet [Nitrostat]",
            "synonym": "Nitrostat 0.4 MG Sublingual Tablet",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708670"
          },
          {
            "rxcui": "207361",
            "name": "Nitroglycerin 0.6 MG Sublingual Tablet [Nitrostat]",
            "synonym": "Nitrostat 0.6 MG Sublingual Tablet",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708685"
          },
          {
            "rxcui": "545278",
            "name": "24 HR Nitroglycerin 0.6 MG\/HR Transdermal Patch [Minitran]",
            "synonym": "Minitran 0.6 MG\/HR 24 HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C1586484"
          },
          {
            "rxcui": "861659",
            "name": "24 HR Nitroglycerin 0.1 MG\/HR Transdermal Patch [Minitran]",
            "synonym": "Minitran 9 MG\/24 HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708407"
          },
          {
            "rxcui": "861661",
            "name": "24 HR Nitroglycerin 0.2 MG\/HR Transdermal Patch [Minitran]",
            "synonym": "24 HR Minitran 0.2 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697956"
          },
          {
            "rxcui": "861663",
            "name": "24 HR Nitroglycerin 0.4 MG\/HR Transdermal Patch [Minitran]",
            "synonym": "24 HR Minitran 0.4 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697961"
          },
          {
            "rxcui": "899521",
            "name": "24 HR Nitroglycerin 0.2 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.2 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697953"
          },
          {
            "rxcui": "899607",
            "name": "24 HR Nitroglycerin 0.4 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.4 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697958"
          },
          {
            "rxcui": "899642",
            "name": "24 HR Nitroglycerin 0.6 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.6 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697963"
          },
          {
            "rxcui": "899660",
            "name": "24 HR Nitroglycerin 0.1 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.1 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0697951"
          },
          {
            "rxcui": "899690",
            "name": "24 HR Nitroglycerin 0.3 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.3 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708497"
          },
          {
            "rxcui": "899700",
            "name": "24 HR Nitroglycerin 0.3 MG\/HR Transdermal Patch [Nitrodisc]",
            "synonym": "24 HR Nitrodisc 0.3 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708498"
          },
          {
            "rxcui": "899705",
            "name": "24 HR Nitroglycerin 0.8 MG\/HR Transdermal Patch [Nitro-Dur]",
            "synonym": "24 HR Nitro-Dur 0.8 MG\/HR Transdermal Patch",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0708546"
          },
          {
            "rxcui": "995019",
            "name": "Nitroglycerin 0.4 MG\/ACTUAT Mucosal Spray [Nitrolingual]",
            "synonym": "Nitrolingual 400 MCG\/ACTUAT Oral Spray",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C0361894"
          },
          {
            "rxcui": "705133",
            "name": "Nitroglycerin 0.4 MG\/ACTUAT Mucosal Spray [NitroMist]",
            "synonym": "NitroMist 0.4 MG\/ACTUAT Mucosal Spray",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": "C1948386"
          },
          {
            "rxcui": "1799434",
            "name": "Nitroglycerin 0.4 MG Oral Powder [Gonitro]",
            "synonym": "Gonitro 0.4 MG Oral Powder",
            "tty": "SBD",
            "language": "ENG",
            "suppress": "N",
            "umlscui": ""
          }
        ]
```

Now, of course we can just mess with our loop to display this in some sane way. Let's see how that looks. 

```
render() {
	// Insert medicines from above here, omitted line for readability
	return (
		<ul className="list-group">
			{medicines.map((med) => {
				return <li className="list-group-item" key={med.rxcui}>
					{med.name} - <u>{med.rxcui}</u><br/>
					<small>{med.synonym}</small>
				</li>
			})}
		</ul>
	);
}
```
Ok, that's starting to get really ugly. It'd be nice if we could extract that into something we could just pass a medication object and it would return the relevant DOM nodes? Remember when I said that we could think of Components as functions that mapped inputs into DOM nodes? That sounds exactly like what we need. So let's create one of those. And yes, I literally mean a function that returns DOM nodes up above the export default line. 


```
const Medicine = function(props) {
	const med = props.med;
	return (
		<li className="list-group-item" key={med.rxcui}>
			{med.name} - <u>{med.rxcui}</u><br/>
			<small>{med.synonym}</small>
		</li>
	)
}
```

Then we can change our App class's render method to look like: 

```
render() {
	// Insert medicines from above here, omitted line for readability
	return (
		<ul className="list-group">
			{medicines.map((med, i) => {
				return <Medicine key={i} med={med}>
			})}
		</ul>
	);
}
```

This is the part where gears should start turning, if you can create functions that return DOM nodes you can fairly easily make your app into components and you can start thinking about your UI in terms of only input to a function. 

You probably, hopefully, noticed that I used `className` in place of `class` that's because, as it turns out, JSX is just javascript and `class` is a reserved keyword. 

Let me restate that for emphasis 

## JSX is just javascript

Basically, the benefit to this is if you can write a function in javascript you can write JSX with some simple rules. 

- Functions can only return one node, if you need to return more than one node, wrap it in a containing node. 
- Tags must be closed (either self closing or with a closing node)
- Lists of things need a unique `key` attribute
- `class` needs to be `className`