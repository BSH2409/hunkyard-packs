---
surface: architecture
tier: edit
languages: typescript
---

- [readonly-borrowed-inputs] Accept an object or array parameter of a new function as `Readonly` and return a new value for changes, unless the function exists to mutate it.
  prefer: function rename(user: Readonly<User>, name: string): User { return { ...user, name } }
  avoid: function rename(user: User, name: string): User { user.name = name; return user }
- [unknown-for-untrusted] Type external or untrusted input as `unknown` and narrow it before use instead of typing it `any`.
  prefer: function parseWebhook(body: unknown): WebhookEvent
  avoid: function parseWebhook(body: any): WebhookEvent
- [validate-instead-of-asserting] Check data from outside the program with a schema or type guard instead of asserting its type with `as`.
  prefer: const user = userSchema.parse(json)
  avoid: const user = json as User
- [infer-types-from-schema] Derive a type from its runtime schema instead of declaring the same shape a second time.
  prefer: type UserInput = z.infer<typeof userSchema>
  avoid: interface UserInput declared beside userSchema
- [type-exported-signatures] Declare parameter and return types on exported functions and public methods, and let local variable types be inferred.
  prefer: export function formatUser(user: User): string
  avoid: export function formatUser(user)
- [exhaustive-union-switch] End a switch meant to handle every member of a discriminated union with an exhaustiveness check, so that a new member fails to compile.
  prefer: default: return assertNever(event)
  avoid: default: return null
- [narrow-instead-of-non-null] Narrow a possibly missing value with a check instead of the non-null assertion operator.
  prefer: if (!user) throw new UserNotFound(id)
  avoid: user!.email
- [catch-as-unknown] Treat a `catch` clause's caught value as `unknown` and narrow it before reading its properties.
  prefer: catch (error: unknown) { if (error instanceof Error) report(error.message) }
  avoid: catch (error: any) { report(error.message) }
- [literal-unions-over-enums] Use a string literal union instead of an `enum` for a new closed set of string values, unless the project uses enums.
  prefer: type Role = 'admin' | 'member'
  avoid: enum Role { Admin = 'admin', Member = 'member' }
- [interface-for-extensible-shapes] Use `interface` for object shapes that are extended or implemented, and `type` for unions, intersections, tuples, and mapped types.
- [named-props-type] Declare the props of a React component, callbacks included, with a named interface or type.
  prefer: function UserCard({ user, onSelect }: UserCardProps)
  avoid: function UserCard({ user, onSelect }: { user: User; onSelect: (user: User) => void })
