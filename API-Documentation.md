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

Generates a JWT using the server's secret key if the `email` and `password` match a record in the `users` table

/verify ['GET']
------------------
`Request: URL_PARAM({ jwt: string; })`

`Response: <HTML/>`

Given a valid JWT token as a URL query parameter, the `access_permissions` field is updated in the `users` table

## Data routes

/employers ['GET'] @private
------------------
`Request: {}`

`Response: { id: string; name: string; }[]`

Returns a list of employers
