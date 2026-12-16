---
surface: architecture
tier: edit
languages: typescript
---

- [unknown-for-untrusted] Type external or untrusted input as `unknown` and narrow it before use instead of typing it `any`.
  prefer: function parseWebhook(body: unknown): WebhookEvent
  avoid: function parseWebhook(body: any): WebhookEvent
- [validate-instead-of-asserting] Check data that crosses a runtime boundary with a validator instead of asserting the expected type with `as`.
  prefer: const user = userSchema.parse(json)
  avoid: const user = json as User
- [infer-types-from-schema] Derive the static type from that schema instead of declaring a parallel type when a runtime schema validates a shape.
  prefer: type UserInput = z.infer<typeof userSchema>
  avoid: interface UserInput declared beside userSchema
- [type-exported-signatures] Declare parameter and return types on exported functions and public methods, and let local variable types be inferred.
  prefer: export function formatUser(user: User): string
  avoid: export function formatUser(user)
- [exhaustive-union-switch] End with an exhaustiveness check so an unhandled member fails to compile when switching over a discriminated union.
  prefer: default: return assertNever(event)
  avoid: default: return null
- [narrow-instead-of-non-null] Narrow a possibly missing value with a check instead of the non-null assertion operator.
  prefer: if (!user) throw new UserNotFound(id)
  avoid: user!.email
- [catch-as-unknown] Treat a `catch` clause's caught value as `unknown` and narrow it before reading its properties.
  prefer: catch (error: unknown) { if (error instanceof Error) report(error.message) }
  avoid: catch (error: any) { report(error.message) }
- [literal-unions-over-enums] Use a string literal union unless interoperability requires an `enum` for a closed set of string values.
  prefer: type Role = 'admin' | 'member'
  avoid: enum Role { Admin = 'admin', Member = 'member' }
- [interface-for-extensible-shapes] Use `interface` for object shapes that are extended or implemented, and `type` for unions, intersections, tuples, and mapped types.
- [readonly-borrowed-inputs] Accept an object or array a function does not own as `Readonly` and return a new value for changes.
  prefer: function rename(user: Readonly<User>, name: string): User
  avoid: user.name = name; return user
- [named-props-type] Declare React component props, including callback props, with a named interface or type.
  prefer: function UserCard({ user, onSelect }: UserCardProps)
  avoid: function UserCard({ user, onSelect }: { user: any; onSelect: Function })
