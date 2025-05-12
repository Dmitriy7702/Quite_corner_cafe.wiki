# ENG:
Phone number validation is represented by an asynchronous function that accesses the [abstractapi](https://phonevalidation.abstractapi.com/v1 /) (the resource verifies correctness) and returns True or False, depending on the result:

```python
async def validate_phone_number(phone_number: str) -> bool:
    """
    This func use api for validating a phone number.
    :param phone_number: number to check
    :return: is phone  valid
    """
    server = 'https://phonevalidation.abstractapi.com/v1/'
    load_dotenv()
    async with ClientSession(timeout=ClientTimeout(total=2)) as session:
        params = {
            'api_key': getenv('phone_validate_api_key'),
            'phone': phone_number
        }
        try:
            async with session.get(server, params=params) as response:
                match response.status:
                    case 200:
                        pass
                    case 503 | 500 | 422:
                        return True
                    case _:
                        return False
                content = await response.json()
                return content.get('valid')
        except TimeoutError:
            return False
```

> params: phone_number (str)

> returns: bool
***

Email validation is represented by an asynchronous function that accesses the [abstractapi](https://email validation.abstractapi.com/v1 ) (the resource verifies correctness) and returns True or False, depending on the result:

```python
async def validate_email(email: str) -> bool:
    """
    This func use api for validating an email
    :param email: e-mail address to check
    :return: is e-mail address valid
    """
    server = 'https://emailvalidation.abstractapi.com/v1'
    load_dotenv()
    async with ClientSession() as session:
        params = {
            'api_key': getenv('email_validate_api_key'),
            'email': email
        }
        async with session.get(server, params=params) as response:
            match response.status:
                case 200:
                    pass
                case 422 | 500 | 503:
                    return True
                case _:
                    return False

            content = await response.json()
            return content.get('is_smtp_valid', dict()).get('value', False)
```

> params: email (str)

> returns: bool

# RUS:
Валидация номера телефона представлена асинхронной функцией, которая обращается к [abstractapi](https://phonevalidation.abstractapi.com/v1/) (ресурс проверяет корректность) и возвращает True или False в зависимости от результата:

```python
async def validate_phone_number(phone_number: str) -> bool:
    """
    This func use api for validating a phone number.
    :param phone_number: number to check
    :return: is phone  valid
    """
    server = 'https://phonevalidation.abstractapi.com/v1/'
    load_dotenv()
    async with ClientSession(timeout=ClientTimeout(total=2)) as session:
        params = {
            'api_key': getenv('phone_validate_api_key'),
            'phone': phone_number
        }
        try:
            async with session.get(server, params=params) as response:
                match response.status:
                    case 200:
                        pass
                    case 503 | 500 | 422:
                        return True
                    case _:
                        return False
                content = await response.json()
                return content.get('valid')
        except TimeoutError:
            return False
```

> params: phone_number (str)

> returns: bool
***

Валидация email представлена асинхронной функцией, которая обращается к [abstractapi](https://emailvalidation.abstractapi.com/v1) (ресурс проверяет корректность) и возвращает True или False в зависимости от результата:

```python
async def validate_email(email: str) -> bool:
    """
    This func use api for validating an email
    :param email: e-mail address to check
    :return: is e-mail address valid
    """
    server = 'https://emailvalidation.abstractapi.com/v1'
    load_dotenv()
    async with ClientSession() as session:
        params = {
            'api_key': getenv('email_validate_api_key'),
            'email': email
        }
        async with session.get(server, params=params) as response:
            match response.status:
                case 200:
                    pass
                case 422 | 500 | 503:
                    return True
                case _:
                    return False

            content = await response.json()
            return content.get('is_smtp_valid', dict()).get('value', False)
```

> params: email (str)

> returns: bool