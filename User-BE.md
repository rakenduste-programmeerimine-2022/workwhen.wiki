## Register
Send this payload to BE for registration ("/user/signup"):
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
Signup returns new User object.

## Login
Send this payload to BE for login ("/user/login"):
`
{
    username,
    password
}
`

Object keys need to be named exactly as stated before. Login return jwt token.

## All
Request to "/user/all" returns all active users (not logically deleted).