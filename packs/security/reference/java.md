---
surface: security
tier: edit
languages: java
---

- [java-spring-authorize-catch-all] List specific `requestMatchers` before broader ones in `authorizeHttpRequests` and end with `anyRequest().authenticated()` or `anyRequest().denyAll()`, so that the first matching rule is the intended one.
  prefer: .requestMatchers("/api/admin/**").hasRole("ADMIN").anyRequest().authenticated()
  avoid: .requestMatchers("/api/**").permitAll().requestMatchers("/api/admin/**").hasRole("ADMIN")
- [java-spring-keep-csrf-enabled] Keep Spring Security's CSRF protection enabled on a `SecurityFilterChain` unless every request on that chain authenticates with an `Authorization` header instead of a cookie.
  prefer: http.csrf(csrf -> csrf.ignoringRequestMatchers("/webhooks/**"))
  avoid: http.formLogin(withDefaults()).csrf(csrf -> csrf.disable())
- [java-enable-method-security] Add `@EnableMethodSecurity` to a `@Configuration` class when relying on `@PreAuthorize` or `@PostAuthorize`, so the annotations are enforced.
- [java-method-security-through-proxy] Call a `@PreAuthorize` method through another bean instead of from the same class, so that the security proxy runs the check.
- [java-actuator-named-endpoints] List Spring Boot Actuator endpoints by name in `management.endpoints.web.exposure.include` instead of `*`.
  prefer: management.endpoints.web.exposure.include=health,info,prometheus
  avoid: management.endpoints.web.exposure.include=*
- [java-bind-request-records] Bind `@ModelAttribute` and `@RequestBody` parameters to a record or request class holding only client-settable fields instead of to a JPA entity.
  prefer: update(@PathVariable long id, @Valid @RequestBody ProfileUpdate body)
  avoid: update(@RequestBody User user) { return ok(users.save(user)); }
- [java-jackson-named-subtypes] Declare polymorphic Jackson types with `@JsonTypeInfo(use = Id.NAME)` and `@JsonSubTypes` instead of `Id.CLASS`, `Id.MINIMAL_CLASS` or default typing.
  prefer: @JsonTypeInfo(use = Id.NAME, property = "type") @JsonSubTypes({@Type(value = Card.class, name = "card")})
  avoid: @JsonTypeInfo(use = Id.CLASS) Object payload;
- [java-harden-jaxp-factories] Set `SUPPORT_DTD` to `false` on `XMLInputFactory` and `ACCESS_EXTERNAL_DTD` to `""` on `TransformerFactory` and `SchemaFactory` before they read untrusted XML.
  prefer: xif.setProperty(XMLInputFactory.SUPPORT_DTD, false); tf.setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "");
  avoid: XMLInputFactory.newInstance().createXMLStreamReader(in)
- [java-spel-variables] Pass request values as variables to a constant SpEL expression instead of building `parseExpression` input from them.
  prefer: ctx.setVariable("name", name); parser.parseExpression("#name.toUpperCase()").getValue(ctx)
  avoid: parser.parseExpression("'" + name + "'.toUpperCase()").getValue()
- [java-cipher-full-transformation] Name the algorithm, mode and padding in `Cipher.getInstance` instead of passing a bare algorithm name whose mode the provider chooses.
  prefer: Cipher.getInstance("AES/GCM/NoPadding")
  avoid: Cipher.getInstance("AES")
- [java-securerandom-tokens] Generate tokens, reset codes, salts and IVs with `SecureRandom` instead of `java.util.Random`, `ThreadLocalRandom` or `Math.random`.
  prefer: secureRandom.nextBytes(tokenBytes)
  avoid: Long.toHexString(ThreadLocalRandom.current().nextLong())
- [java-path-startswith-containment] Check an input-derived path with `base.resolve(name).normalize()` and `Path.startsWith(base)` on an absolute base instead of `String.startsWith` on path text.
  prefer: Path target = base.resolve(name).normalize(); if (!target.startsWith(base)) throw new SecurityException(name);
  avoid: if (new File(baseDir, name).getAbsolutePath().startsWith(baseDir)) { ... }
