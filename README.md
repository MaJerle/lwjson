# LwJSON — Lightweight JSON parser for embedded systems

[![Build & Test](https://github.com/MaJerle/lwjson/actions/workflows/build-and-test.yml/badge.svg?branch=develop)](https://github.com/MaJerle/lwjson/actions/workflows/build-and-test.yml)
[![Release](https://img.shields.io/github/v/release/MaJerle/lwjson)](https://github.com/MaJerle/lwjson/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwJSON.svg)](https://registry.platformio.org/libraries/majerle/LwJSON)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwjson)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwjson/)

LwJSON is a generic JSON parser and serializer library optimized for embedded systems, written in C11.
It offers two parsing modes: a classic token-based parser for JSON data available in one linear memory block,
and a streaming parser that processes input character by character and fits ultra-small microcontrollers.
No `malloc`, no recursion, and zero-copy access to values in the original input string.

**[📖 Documentation](https://docs.majerle.eu/projects/lwjson/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwjson/releases)**

## Features

- Written in C (C11), compatible with `stdint.h` data types
- RFC 4627 and RFC 8259 compliant
- Based on static token allocation with optional application dynamic pre-allocation
- No recursion during parse operation
- Re-entrant functions
- Zero-copy, no `malloc` or `free` functions used
- Supports streaming parsing as secondary option
- Optional support for inline comments with `/* comment... */` syntax between any _blank_ region of input string
- JSON serializer separate module, with fixed-buffer or callback-driven chunked output
- Optional 64-bit integer serialization
- Stream parser stack-sequence helper macros for matching nested structures
- Distinct integer and real number token types
- Dedicated string escape/unescape utility API
- Advanced find algorithm for tokens
- Test coverage is available
- User friendly MIT license

## Quick start

```c
#include <stdio.h>
#include "lwjson/lwjson.h"

/* LwJSON instance and tokens */
static lwjson_token_t tokens[128];
static lwjson_t lwjson;

int
main(void) {
    lwjson_init(&lwjson, tokens, LWJSON_ARRAYSIZE(tokens));
    if (lwjson_parse(&lwjson, "{\"mykey\":\"myvalue\",\"cars\":[{\"brand\":\"Porsche\"}]}") == lwjsonOK) {
        const lwjson_token_t* tkn;
        size_t len;

        /* Find value by key */
        if ((tkn = lwjson_find(&lwjson, "mykey")) != NULL) {
            const char* str = lwjson_get_val_string(tkn, &len);
            printf("mykey: %.*s\r\n", (int)len, str);
        }

        /* Find value in array, "#0" selects the first element */
        if ((tkn = lwjson_find(&lwjson, "cars.#0.brand")) != NULL) {
            const char* str = lwjson_get_val_string(tkn, &len);
            printf("First car brand: %.*s\r\n", (int)len, str);
        }

        /* Call this when not used anymore */
        lwjson_free(&lwjson);
    }
    return 0;
}
```

See _Data access_ in the [documentation](https://docs.majerle.eu/projects/lwjson/) for the full path syntax.

### Streaming parser

For large inputs or devices with very little RAM, the streaming parser processes one character at a time and reports each element through a callback:

```c
static void
prv_callback_func(lwjson_stream_parser_t* jsp, lwjson_stream_type_t type) {
    /* Value of the "k1" key in the root object */
    if (jsp->stack_pos >= 2 && lwjson_stack_seq_2(jsp, 0, OBJECT, KEY) && strcmp(jsp->stack[1].meta.name, "k1") == 0) {
        printf("Got key '%s' with value '%s'\r\n", jsp->stack[1].meta.name, jsp->data.str.buff);
    }
    (void)type;
}

lwjson_stream_parser_t stream_parser;
lwjson_stream_init(&stream_parser, prv_callback_func);
for (const char* chr = json_str; *chr != '\0'; ++chr) {
    lwjson_stream_parse(&stream_parser, *chr);
}
```

### Serializer

```c
char buff[64];
size_t len;
lwjson_serializer_t serializer;

lwjson_serializer_init(&serializer, buff, sizeof(buff));
lwjson_serializer_start_object(&serializer, NULL, 0);
lwjson_serializer_add_string(&serializer, "name", 4, "LwJSON", 6);
lwjson_serializer_add_int(&serializer, "version", 7, 1);
lwjson_serializer_end_object(&serializer);
if (lwjson_serializer_finalize(&serializer, &len) == lwjsonOK) {
    printf("%.*s\r\n", (int)len, buff); /* {"name":"LwJSON","version":1} */
}
```

More examples are in [examples](examples) and in the [documentation](https://docs.majerle.eu/projects/lwjson/).

## Configuration

Settings are configured in the `lwjson_opts.h` file.
Copy [lwjson/src/include/lwjson/lwjson_opts_template.h](lwjson/src/include/lwjson/lwjson_opts_template.h) to your project, rename it to `lwjson_opts.h`,
and override the defaults listed in [lwjson_opt.h](lwjson/src/include/lwjson/lwjson_opt.h).
See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwjson/) for details.

## Add to your project

### CMake

```cmake
set(LWJSON_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwjson_opts.h) # Optional, default options are used otherwise
add_subdirectory(path/to/lwjson/lwjson)
target_link_libraries(${PROJECT_NAME} PRIVATE lwjson)
```

Link `lwjson_debug` instead to also get the debug print functions (`lwjson_print_token`, `lwjson_print_json`).
Optional compiler options and definitions can be set with `LWJSON_COMPILE_OPTIONS` and `LWJSON_COMPILE_DEFINITIONS`, see [lwjson/library.cmake](lwjson/library.cmake).

### Any other build system

1. Copy the `lwjson` folder to your project
2. Add `lwjson/src/include` to the include path
3. Add the source files from `lwjson/src/lwjson/` to the build
4. Create `lwjson_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwJSON is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwJSON). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwJSON
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwJSON is released under the [MIT license](LICENSE).
