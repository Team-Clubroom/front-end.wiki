## Login and Registration

/register ['POST']
------------------
`Request: { user_first_name, user_last_name, email, password }`

`Response: { message: string }`

Request's `email` is checked against records in `db.users`. If no matching `email` is found, new record in `db.users` is created with `access_permissions` = `Null` and `pending_registr_expiry_datetime` equal to the current date-time plus 72 hours. Also, an email is sent with a JWT which expires as of the `pending_registr_expiry_datetime`. If matching `email` is found in `db.users` with `access_permissions` = `Null`, then an email is sent with an updated JWT, and the `pending_registr_expiry_datetime` is updated in `db.users`. If matching `email` is found in `db.users` with `access_permissions` not `Null`, then an error is returned indicating that the request's `email` is already associated with a validated account.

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
```
Request: {}
```
```
Response: 
{
   data: [
      {
          id: string;
          name: string;
          address: {
              line1: string;
              line2: string;
              city: string;
              state: string;
              zipCode: string;
          };
          foundedDate: string;
          dissolvedDate: string;
          bankruptcyDate: string;
          industrySectorCode: number;
          status: string;
          legalStatus: string;
      }
   ],
   message: "n employers fetched"
}
```

Returns a list of employers

/employers-graph ['POST']
------------------
```
Request: { employer_name }
```
```
Response:
{
    employers: [
        {
            employer_name: string;
            employer_addr_city: string;
            employer_founded_date; string;
            employer_industry_sector_code: int;
            employer_status; string;
        },
        {
            employer_name: string;
            employer_addr_city: string;
            employer_founded_date; string;
            employer_industry_sector_code: int;
            employer_status; string;
        },
        (...)
    ],
    mapping: [
        {
            parent_node: string;
            child_node: string;
        },
        {
            parent_node: string;
            child_node: string;
        },
        (...)
    ],
}
```

Returns a tree which includes the searched employer.

## Email service

google_script_url
-----------------
`Request: {first_name: string; email: string; verification_url: string; admin_token: string}`

`Response: {}`

Sends an HTML template email with a verification url. Consult admin for actual `google_script_url` value as well as `admin_token` value

