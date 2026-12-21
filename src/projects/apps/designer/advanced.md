# Advanced Styles

The **Advanced** panel lets you set any CSS property on a component, including ones that have no panel of their own in the designer. Use it for things like opacity, z-index, positioning, overflow, cursors, transforms and transitions.

You'll find it at the bottom of a component's style properties, below the Typography, Background, Size, Spacing, Box Shadow and Border panels. It starts collapsed. Click the panel header or the arrow to open it, and the designer remembers whether you left it open or closed.

## Writing styles

Styles are written as a JSON object. Each key is a CSS property name in **camelCase** and each value is a string or a number:

```json
{
	"opacity": 0.8,
	"zIndex": 10,
	"cursor": "pointer",
	"overflow": "hidden",
	"transition": "opacity 200ms ease-in-out"
}
```

Changes are applied as you type, after a short pause, so you can watch the component update in the canvas.

### Property names

Write CSS property names in camelCase rather than the hyphenated form you'd use in a stylesheet. For example:

| CSS                | Advanced panel   |
| ------------------ | ---------------- |
| `z-index`          | `zIndex`         |
| `text-align`       | `textAlign`      |
| `justify-content`  | `justifyContent` |
| `pointer-events`   | `pointerEvents`  |

CSS custom properties (variables) are written as they are, starting with `--`:

```json
{
	"--accent": "#4f46e5",
	"outlineColor": "var(--accent)"
}
```

### Values

- **Numbers** are fine for unitless properties such as `opacity`, `zIndex`, `flexGrow` and `lineHeight`. For most other properties a bare number is treated as pixels, so `"top": 8` gives `8px`.
- **Strings** can hold any valid CSS value, including units, keywords, colours and functions: `"50%"`, `"auto"`, `"rgba(0, 0, 0, 0.5)"`, `"calc(100% - 16px)"`, `"translateY(-2px)"`.
- Values can't be nested objects or arrays. For CSS that needs selectors, such as `:hover` or child elements, use [classes](../classes) instead.

## Properties that have their own panel

Properties with a dedicated panel above, such as `color`, `fontSize`, `backgroundColor`, `width`, `padding`, `margin`, `borderRadius` and `boxShadow`, are edited in that panel and don't appear in the Advanced panel.

If you type one of these into the Advanced panel it is still applied, but when you click away from the editor it moves out of the Advanced panel into its own panel, where you'll find it from then on.

If a component hides one of the standard panels (for example, a component with no Typography settings), the properties that panel would normally handle can be set in the Advanced panel instead.

## Values from data

The Advanced panel only shows plain text and number values. Styles set to a datachip or another dynamic value aren't shown here and aren't changed when you edit or reset the panel.

## Viewports

If the component has viewports turned on, the Advanced panel edits the styles for the viewport you're currently viewing, just like the other style panels. Switch viewport to set different values for each screen size.

## Errors

If the JSON can't be used, the message below the editor turns red and explains why, and nothing is applied until it's fixed. Your text is kept so you can correct it. Common causes:

| Message | What to check |
| ------- | ------------- |
| `Invalid JSON: …` | A missing comma, a trailing comma, or a property name or text value without double quotes. |
| `Expected an object of style properties` | The content must be wrapped in `{ }`. |
| `Invalid property name "…"` | Use camelCase, e.g. `zIndex` rather than `z-index`. |
| `"…" must be a string or number` | Values can't be `true`/`false`, `null`, objects or arrays. |

## Removing and resetting styles

- To remove a single style, delete its line from the editor.
- To remove every style in the Advanced panel at once, click **Reset** (the circular arrow) in the panel header. This only clears the properties shown in the Advanced panel: styles set in the other panels, and values from data, are kept.

You can also undo changes made in the Advanced panel in the same way as any other change in the designer.
