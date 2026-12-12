---
surface: api
tier: edit
languages: python
---

- [inject-request-resources] Obtain database sessions, clients, and the current user through `Depends` instead of constructing them inside the route handler.
  prefer: db: AsyncSession = Depends(get_db)
  avoid: db = SessionLocal()
- [use-async-io-in-async-routes] In an `async def` route, use async clients for database, HTTP, and file I/O instead of blocking calls.
  prefer: await http_client.get(url)
  avoid: requests.get(url)
- [declare-response-models] Set `response_model` on each endpoint that returns application data.
  prefer: @router.get("/users/{user_id}", response_model=UserRead)
  avoid: return user.__dict__
- [exclude-secrets-from-responses] Leave passwords, password hashes, tokens, and internal auth state out of response models.
- [separate-payload-schemas] Define separate Pydantic models for a resource's create payload, update payload, and response.
  prefer: UserCreate, UserUpdate, UserRead
  avoid: one User model for input and output
- [constrain-fields-declaratively] When Pydantic can express a validation rule, declare it as a field constraint instead of checking it by hand.
  prefer: age: int = Field(ge=0, le=150)
  avoid: if body.age < 0: raise HTTPException(422)
- [keep-routes-thin] Keep FastAPI route functions to dependency wiring, calling a service, and mapping its result to a response.
- [build-app-in-factory] Construct the FastAPI application in a `create_app()` factory instead of at module import.
