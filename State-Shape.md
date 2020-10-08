```js
{
	entities: {
		users: {
			1: {
				id: 1,
				username: 'bbowen',
				email: 'bbowen1036@gmail.com'
			}
			2: {
				id: 2,
				username: 'ratherBfishin',
				email: 'motorboatin@aol.com'
			}
		},

		products: {
			1001: {
				id: 1001,
				name: 'Local Wild King Salmon',
				price: 23.95,
				category_id: [1, 2]
			}
			1002: {
				id: 1002,
				name: 'Tuna Steaks, Yellowfin',
				price: 22.95,
				category_id: [1]
			}
		},

                categories: {
			201: {
				id: 201,
				category: 'Finfish'
			}
			202: {
				id: 202,
				category: 'Shellfish'
			}
			203: {
				id: 203,
				category: 'Charcuterie'
			}
		},

		shoppingCarts: {
			2001: {
				id: 2001,
				user_id: 1,
				product_id: [1001, 1002],
				product_quantity: 2
			}
		},

		emailSubscriptions: {
			501: {
				id: 501,
				name: 'Sponge Bob',
				email: 'pineapplehouse@hotmail.com'
			}
		},
	},
	session: {
		currentUser: 1
	},
	ui: {
		modalOpen: true
	},
	errors: {
		userErrors: ["Please log in to see Daily Specials."],
		sessionErrors: ["Please enter correct username or password."],
	}
}
```