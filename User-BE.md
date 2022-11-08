## Register
Send this payload to BE for registration ("/signup"):
`
{
    username,
    email,
    password,
    fullname,
    contact,
    birthday
}
`
Object keys need to be named exactly as stated before, after colon add value (i.e `username: formValue.username`).
Signup return new User object.

## Login
Send this payload to BE for login ("/login"):
`
{
    username,
    password
}
`
Object keys need to be named exactly as stated before. Login return jwt token.

## All
Request to "/all" returns all active users (not logically deleted).