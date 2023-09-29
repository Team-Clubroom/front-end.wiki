## Login and Registeration

/register ['POST']
------------------
`Request: { name, email, password }`

`Response: { message: string }`

Creates an entry in the `users` table and sets the `access_permissions` field to `null` indicating the account hasn't been verified yet

/login ['POST']
------------------
`Request: { email, password }`

`Response: { message: string, date: { jwt: string; } }`

/verify ['GET']
------------------
`Request: URL_PARAM({ jwt: string; })`

`Response: <HTML/>`

## Data routes

/employers ['GET'] @private
------------------
`Request: {}`

`Response: { id: string; name: string; }`
