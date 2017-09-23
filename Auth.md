# API Auth

About auth using core winners

## [POST] - /auth/login

### Request
`
{
    "email": "email@teste.com",
    "password": "123456"
}
`

### Response 200
`
{
    "token": "current token access"
}
`

### Response 401
`
{
    "user_not_found"
}
`

### Response 500
`
{
    "token_expired"
}
`
or
`
{
    "token_absent"
}
`
