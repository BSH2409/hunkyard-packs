---
surface: api
tier: prompt
languages: python
---

- [inject-request-resources] Obtain database sessions, clients, and the current user through `Depends` instead of constructing them inside the route handler.
  prefer: db: AsyncSession = Depends(get_db)
  avoid: db = SessionLocal()
- [use-async-io-in-async-routes] Use async clients for database, HTTP and file I/O in an `async def` route instead of blocking calls.
  prefer: await http_client.get(url)
  avoid: requests.get(url)
- [declare-response-models] Declare the response shape of each endpoint that returns application data, with `response_model` or a return annotation.
  prefer: @router.get("/users/{user_id}", response_model=UserRead)
  avoid: @router.get("/users/{user_id}")
- [exclude-secrets-from-responses] Leave passwords, password hashes and internal auth state out of response models, and tokens out of all but the sign-in response.
- [separate-payload-schemas] Define separate Pydantic models for a resource's create payload, update payload, and response.
  prefer: UserCreate, UserUpdate, UserRead
  avoid: one User model for input and output
- [constrain-fields-declaratively] Declare a validation rule Pydantic can express as a field constraint instead of checking it by hand.
  prefer: age: int = Field(ge=0, le=150)
  avoid: if not 0 <= body.age <= 150: raise HTTPException(422)
- [keep-routes-thin] Keep route functions to dependency wiring, calling a service and mapping its result when the project has a service layer.
- [build-app-in-factory] Construct a new FastAPI application in a `create_app()` factory instead of at module import.
