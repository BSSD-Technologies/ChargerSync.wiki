Here we will define the best practices for working in Next.js, as determined for this specific project. This is to ensure uniformity of code styling throughout the project.

## Link
All page routing must be wrapped with the Next.js `Link` component. This is to avoid page reloading every time that a link is clicked.

Follow the provided example:

```
<Link passHref href="/input-data">
  <Button variant="contained">
    Generate a Schedule
  </Button>
</Link>
```

Notice that the `Link` component passes its `href` to the child component. You no longer need to put an `href` for the child component.

## Number Input
Material UI does not recommend using `type="number"` for it's `TextField` input component. Instead, we can use any `OutlinedInput`, `FilledInput`, or `Input` component with `inputComponent={"input"}`.

Follow the provided example:

```
<OutlinedInput
  inputComponent={"input"}
  inputProps={{
    type: "number"
  }}
/>
```