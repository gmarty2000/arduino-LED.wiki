# LED
_This library allows to manage a LED._<br>
**Some methods require to connect the LED to a PWM PIN (this method are marked with the `*` character).**
## Versions
- [Latest Version (Version 1.1.0)](#version-110)
- [Version 1.0.0](#version-100)
### Version 1.1.0
| Method         | Type        | Description                                     | Returns  | Parameters                |
| ---            | ---         | ---                                             | ---      | ---                       |
| `LED()`        | Constructor | _Creates a new instance<br>of the class LED._   | `void`   | `int pin`                 |
| `on()`         | Method      | _**Turns on** the LED._                         | `void`   |                           |
| `off()`        | Method      | _**Turns off** the LED._                        | `void`   |                           |
| `brightness()*`| Method      | _**Sets the brightness**<br>of the LED._        | `void`   | `int light`<br>`int time` |
| `blink()`      | Method      | _**Blinks**_ the LED.                           | `void`   | `int time`                |
| `fadeIn()*`    | Method      | _Creates a **fade-in effect**<br>on the LED._   | `void`   | `int time`                |
| `fadeOut()*`   | Method      | _Creates a **fade-out effect**<br>on the LED._  | `void`   | `int time`                |
|`sendMorseCode()`|Method | _Simulates the Morse code<br>with LED light signals._| `void`   |`Morse morse`<br>`int time`|
| `toString()`   | Method      | _Returns the information<br>about the LED object._ | `String` |                        |

### Version 1.0.0
| Method         | Type        | Description                                     | Returns  | Parameters                |
| ---            | ---         | ---                                             | ---      | ---                       |
| `LED()`        | Constructor | _Creates a new instance<br>of the class LED._   | `void`   | `int pin`                 |
| `on()`         | Method      | _**Turns on** the LED._                         | `void`   |                           |
| `off()`        | Method      | _**Turns off** the LED._                        | `void`   |                           |
| `brightness()*`| Method      | _**Sets the brightness**<br>of the LED._        | `void`   | `int light`<br>`int time` |
| `blink()`      | Method      | _**Blinks**_ the LED.                           | `void`   | `int time`                |
| `fadeIn()*`    | Method      | _Creates a **fade-in effect**<br>on the LED._   | `void`   | `int time`                |
| `fadeOut()*`   | Method      | _Creates a **fade-out effect**<br>on the LED._  | `void`   | `int time`                |
| `toString()`   | Method      | _Returns the information<br>about the LED object._ | `String` |                        |