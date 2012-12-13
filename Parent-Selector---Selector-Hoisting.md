When using **Nested rules**, it is difficult to override a rule based on the context of a parent selector.  Normally, this would require you to duplicate the nesting.  For example:

	.car {
		.exterior {
			color: white;
			...
		}
		.interior {
			color: gray;
			...
		}
	}
	.car.lancer {
		.exterior {
			color: yellow;
		}
		.interior {
			color: black;
		}
	}

The code would be greatly improved if the overriding rules could be inline, right next to the original rules.  
Putting a selector before an ampersand `&` will "hoist" the selector to the outer-most scope.  This feature is known as **Selector Hoisting**.  
The above code can be rewritten as follows:  

	.car {
		.exterior {
			color: white;
			.lancer& { color: yellow; }
			...
		}
		.interior {
			color: gray;
			.lancer& { color: black; }
			...
		}
	}

The selector `.lancer&` will be combined with the outer-most scope, `.car`, to form the selector `.lancer.car`.
