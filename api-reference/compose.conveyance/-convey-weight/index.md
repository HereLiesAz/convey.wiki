//[convey](../../../index.md)/[compose.conveyance](../index.md)/[ConveyWeight](index.md)

# ConveyWeight

[common]\
enum [ConveyWeight](index.md) : [Enum](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-enum/index.html)&lt;[ConveyWeight](index.md)&gt; 

Visual weight in the Conveyance hierarchy.

The Manifesto says: &quot;Dynamic color implicitly prioritizes.&quot; That's incomplete. Color alone can't enforce hierarchy — a developer can paint everything Primary. Weight makes the hierarchy structural.

Rules enforced at runtime (debug builds):

- 
   [Hero](-hero/index.md): Only one per ConveySystem scope. This IS the product's defining moment.              A screen with two heroes has no hero. The system will tell you.
- 
   [Primary](-primary/index.md): Strongly interactive. Limited to ConveySystem.maxPrimary per scope.              Defaults to 3. A screen with twelve primary actions has no primary action.
- 
   [Secondary](-secondary/index.md): Supporting. Unlimited. The system trusts you here.
- 
   [Ghost](-ghost/index.md): Present but inert. Marks decorative elements explicitly — they are not              forgotten, they are acknowledged as intentionally passive.

The most important weight is [Hero](-hero/index.md). A product that cannot identify its hero moment has not finished designing itself.

## Entries

| | |
|---|---|
| [Hero](-hero/index.md) | [common]<br>[Hero](-hero/index.md)<br>The single most important action or element on this surface. The product's identity lives here. If you cannot decide what is Hero, that is a design problem, not a parameter to fudge. |
| [Primary](-primary/index.md) | [common]<br>[Primary](-primary/index.md)<br>Strongly interactive. Draws the eye. Communicates &quot;this is what you probably want next.&quot; Use for primary CTAs, key navigation, the action that advances the user's goal. |
| [Secondary](-secondary/index.md) | [common]<br>[Secondary](-secondary/index.md)<br>Supporting interactive. Visible but not commanding. Offers options, not directives. |
| [Ghost](-ghost/index.md) | [common]<br>[Ghost](-ghost/index.md)<br>Present but inert. Explicitly declared as non-interactive or decorative. This is not laziness — it is honesty. Ghost elements that behave like Primary elements are the source of the &quot;construction zone&quot; problem. |

## Properties

| Name | Summary |
|---|---|
| [entries](entries.md) | [common]<br>val [entries](entries.md): [EnumEntries](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.enums/-enum-entries/index.html)&lt;[ConveyWeight](index.md)&gt;<br>Returns a representation of an immutable list of all enum entries, in the order they're declared. |
| [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043) | [common]<br>expect val [name](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-372974862%2FProperties%2F1943965043): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043) | [common]<br>expect val [ordinal](../../compose.conveyance.foundation/-convey-parallax-direction/-vertical/index.md#-739389684%2FProperties%2F1943965043): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |

## Functions

| Name | Summary |
|---|---|
| [valueOf](value-of.md) | [common]<br>fun [valueOf](value-of.md)(value: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)): [ConveyWeight](index.md)<br>Returns the enum constant of this type with the specified name. The string must match exactly an identifier used to declare an enum constant in this type. (Extraneous whitespace characters are not permitted.) |
| [values](values.md) | [common]<br>fun [values](values.md)(): [Array](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-array/index.html)&lt;[ConveyWeight](index.md)&gt;<br>Returns an array containing the constants of this enum type, in the order they're declared. |