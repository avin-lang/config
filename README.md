# config

Typed settings for an Avin program, read when it starts from a HOCON file and the environment. A
program describes its settings as its own data types; `config.load` reads them, and where anything is
wrong it reports **every** problem at once, each at the line or the variable it came from.

```avin
import avin.time.{Duration, seconds}
import dev.avinlang.config
import dev.avinlang.config.{FromConfig, Invalid, Secret, Validate}

data Database(url: string, password: Secret, poolSize: int = 10) derives FromConfig

impl Validate for Database
  validate() -> Vector[Invalid] = if poolSize < 1 then [Invalid("poolSize", "must be at least 1")] else []

data AppSettings(port: int = 8080, database: Database, idle: Duration = seconds(30)) derives FromConfig

main()
  config.load[AppSettings]("app.hocon", env = "APP") match
    Ok(settings) -> println(s"port ${settings.port}, ${settings.database}")
    Err(e) -> eprintln(e)
```

With this `app.hocon` and `APP_DATABASE_PASSWORD` set, it prints
`port 8080, Database(postgres://db/app, <secret>, 4)`:

```hocon
database {
  url = "postgres://db/app"
  poolSize = 4
}
```

With this one, and no variables, it prints four problems, one a line:

```hocon
port = eighty
database {
  url = "postgres://db/app"
  poolsize = 4
}
idle = 30
```

```text
app.hocon:1:8: port: "eighty" is not an integer
database.password: missing: set it in app.hocon or with APP_DATABASE_PASSWORD or APP_DATABASE_PASSWORD_FILE
app.hocon:4:3: database.poolsize: unknown setting; did you mean poolSize?
app.hocon:6:8: idle: "30" has no unit: write 30s, 30ms or 30 minutes
```

The package's module is **`dev.avinlang.config`**; the import binds `config`. A program depends on it
in its `avin.hocon`:

```hocon
dependencies {
  config { git = "github.com/avin-lang/config", version = "0.0.2" }
}
```

It needs avin 0.0.81 or later.

It reads HOCON with the [hocon](https://github.com/avin-lang/hocon) package, which binds the Sysl
package of that name, so **building a program that uses it needs the `sysl` command** on the machine,
which Homebrew installs along with avin. The program built does not need it.

## Reading

```text
load[A: FromConfig](file: string, env: string = "", optional: bool = false,
    allowUnknownKeys: bool = false, allowUnknownVariables: bool = false) -> Result[A, ConfigError]
parse[A: FromConfig](text: string, source: string = "settings", env: string = "",
    variables: Map[string, string] = Map.empty[string, string](),
    readFile: (string) -> Result[string, string] = noFiles,
    allowUnknownKeys: bool = false, allowUnknownVariables: bool = false) -> Result[A, ConfigError]
```

`load` reads the file and the process's variables. `parse` is the same reading of text and variables
given to it, `source` being the name its problems give the text, and depends on nothing else, so a
test passes it what it likes. `readFile` reads the file a secret's `_FILE` variable names.

**A file may be optional**: with `optional = true` a file that does not exist is read as an empty
one, so a container can be configured by variables alone. A required file that does not exist is one
problem: `app.hocon: the file does not exist`.

## What is read

A type is read from settings by deriving `FromConfig`. Each field is a setting under its name, or under
the name a `@ConfigKey("pool_size")` annotation gives it.

| Type | Written as |
| --- | --- |
| `bool` | `true`, `false`; also `yes`, `no`, `on`, `off` |
| `int`, `long`, `real` | a number |
| `string` | any text; a number or a boolean written without quotes is its text |
| `Duration` | a number and a unit: `30s`, `500ms`, `1.5 hours`, `5 minutes` |
| `ByteSize` | a number and a unit: `10MB`, `16KiB`, `1.5 GiB`; a number alone is bytes |
| `Secret` | text that is never shown |
| `Option[A]` | an `A`, or nothing; left out or `null`, it is `None` |
| `Vector[A]` | an array; one of text may also be one string separated by commas |
| `Map[K, A]` | an object whose keys are the map's, `K` a `string`, `int` or `long` |
| a data type or class | an object of its settings |
| an enumeration | the name of one of its variants |
| a type of several variants | an object naming its variant under `type`, or `@ConfigTag("kind")`'s key |

- **Text is read the same wherever it is written.** `port = "9090"`, `port = 9090`, `port = ${PORT}`
  and the variable `APP_PORT=9090` are all the `int` 9090: a quoted number is a string to HOCON, the
  same value a reference or a variable gives, and each is read as the setting's type reads text.
- **A duration needs its unit**: `ns`, `us`, `ms`, `s`, `m`, `h`, `d`, or a name such as `millis`,
  `seconds` or `minutes`. A number alone could mean any of them, so it is refused, saying how to write
  it. A duration finer than a microsecond is refused rather than rounded.
- **A size's units** are `B`, `kB`, `MB`, `GB`, `TB`, `PB` and `EB` in powers of 1,000, and `K`, `M`,
  `G`, `T`, `P` and `E`, with or without `i` or `iB`, in powers of 1,024. `config.parseDuration` and
  `config.parseByteSize` read text alone.
- **A setting left out** takes the field's default, then its type's `Missable` answer (`None` for an
  `Option`), and otherwise is read from nothing: a section whose every setting has a default is
  read that way, and anything else is missing, a problem naming the setting and the variable that
  would set it.
- **`null`** sets an `Option` to `None`, even one whose default is `Some`; for any other setting it
  is a problem.
- **A type of several variants** is an object naming its variant: `store { type = disk, path = /x }`.
  A variant without fields may also be written as its name alone, `store = memory`.

## Problems

```text
data Problem(path: string, place: string, message: string)
data ConfigError(problems: Vector[Problem])
```

A `ConfigError` holds every problem found, in the order of the settings, and shows them one a line.
A problem shows as its place, its dotted path and its message, leaving out what does not apply:
`app.hocon:3:7: database.poolSize: "x" is not an integer`. Its place is where the setting was
written, `file:line:column`, or the name of the variable that set it. An element's path has its
index, `hosts[1]`, and a key that is not a plain name is quoted, `labels."eu.west"`. Text that is
not HOCON is one problem, at its place.

**A key no setting has is a problem**, since it is nearly always a typing slip, and the nearest known
key is suggested. `allowUnknownKeys = true` lets them be. **A key beginning with `_` is never a
setting**: it is where a file keeps what its references share, so it is never unknown:

```hocon
_pool { poolSize = 4, url = "postgres://db/app" }
database = ${_pool} { password = hunter2 }
```

## The environment

With `env = "APP"`, a variable overrides the file's setting: the prefix, `_`, and the setting's path,
each name upper case with its camel-case words separated by `_`. `database.poolSize` is
`APP_DATABASE_POOL_SIZE`, `HTTPPort` is `HTTP_PORT`, and any character but a letter or a digit is a
`_`. Upper case is each character's own, so `größe` is `GRÖßE`. Without `env`, no variable overrides
anything.

- **The names come from the type**, never guessed back from a variable, and two settings whose
  variables would be one are a problem naming both; `@ConfigKey` renames one.
- **A variable overrides the file, and the file overrides the default.** Its text is read as the
  setting's type reads text, and a problem with it is placed at the variable: `APP_PORT: port: "x" is
  not an integer`.
- **A list is set by one variable**, its elements separated by commas, white space around each taken
  off: `APP_HOSTS=a.example, b.example`. An empty variable is no elements. A list of sections, a map
  and a type of several variants have no variable; they are written in the file.
- **An empty variable is empty text**: a `string`'s, an `Option` of text without a value, and a
  problem for a number.
- **A variable with the prefix that no setting has is a problem**, with the nearest name: a typing
  slip in production is worse than in a file. `allowUnknownVariables = true` lets them be. A problem
  never shows a variable's value.
- **A section with a default, set in part by a variable**, is read from the variables, its other
  settings taking their own defaults, not those of the section's default value.
- **`${NAME}` in the file is the process's variable `NAME`**, with or without `env`, and its text is
  read as the setting's type reads it.

## Secrets

`Secret` holds text that is never shown. It displays as `<secret>`, so interpolation, `println`, the
derived display of a type holding one and every problem leave its text out; `secret.reveal` is the
text, asked for by name. No message about a secret holds its text, not even one about text that could
not be read.

A secret may be read from a file, as a container's secrets are mounted: `APP_DATABASE_PASSWORD_FILE`
names a file whose text, one trailing new line taken off, is `database.password`. Setting both
`APP_DATABASE_PASSWORD` and `APP_DATABASE_PASSWORD_FILE` is a problem.

## A program's own checks

A type checks its values once they are read by implementing `Validate`, naming the setting at fault
by its field's name, or `""` for the value as a whole. Each refusal is a problem in the same list,
placed where that setting was written, in the file or by a variable:

```text
trait Validate
  validate() -> Vector[Invalid] = []

data Invalid(setting: string, message: string)
```

A value is checked only when every setting in it was read, so a refusal never follows from a value
that is already a problem.

## Listing the settings

```text
settings[A: FromConfig](env: string = "") -> Vector[Setting]
data Setting(path: string, typeText: string, hasDefault: bool, variable: string, secret: bool)
```

Each setting a type has, in order, with its type, whether it may be left out, the variable that sets
it under the prefix `env` (`""` where none does) and whether it is a secret: what a program prints as
its own help. A type met again inside itself is listed once, as one setting.

## A type of a program's own

A type read from text implements `FromConfig` with `Reading.fromText`, saying what it expects and
how text becomes a value; its refusal is a problem placed at the setting:

```avin
import dev.avinlang.config.{FromConfig, Reading}

data Port(number: int)

impl FromConfig for Port
  static read(r: Reading) -> Option[Port] = r.fromText("a port", text -> portOf(text))

portOf(text: string) -> Result[Port, string] = text.toIntOption() match
  Some(n) -> if 1 <= n <= 65535 then Ok(Port(n)) else Err(s"$n is not a port: use 1 to 65535")
  None -> Err(s"\"$text\" is not a port")
```

`port = 0` is then `app.hocon:1:8: port: 0 is not a port: use 1 to 65535`, and `port { n = 1 }` is
`app.hocon:1:6: port: expected a port, found an object`. Such a type has a variable, as any type
read from text does. `FromConfig` is:

```text
trait FromConfig: Missable, Validate
  static read(r: Reading) -> Option[Self]
  static form(seen: Vector[string]) -> Form = Text
```

`read` is the value, or `None` with each reason reported through the reading (`r.problem(message)`);
`form` says how the type is written, for listing settings and naming variables.

## Licence

ISC: see `LICENSE`.
