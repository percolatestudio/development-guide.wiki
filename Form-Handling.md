*note this is still in flux*

The idea is to handle forms in a very simple and transparent way with a minimum of magic.

The keystone is the `FormWatcher` library, that essentially takes a form and serializes it reactively.

Additionally, we've settled on some state handling patterns that attempt to avoid the session and be less global.

## Storing state on the template instance

The overarching pattern is to try and store the state of a template on the template instance itself. So instead of writing state to the session, you use a state variable on the instance, like:

```
Template.X.created = function() {
  this.open = new ReactiveVar(false);
}

Template.X.helpers({
  open: function() {
    return Template.instance().open.get();
  }
});
```

This is a pattern that should be supported natively by Views in a future version of Blaze. But for now it means that you can be very explicit and local about state.

**XXX: is this a good idea? I haven't decided**
If you attach a few state variables to a template, it can be a good idea to create a helper for the instance:

```
Template.X.helpers({
  template: function() {
    return Template.instance();
  }
});
```

Then you can use `{{#if template.open.get}}` inside your template's HTML. (XXX: if https://github.com/meteor/meteor/issues/2923 is fixed, we could make this a global helper too?).

## Form Watcher

The `form-watcher` packages exports two symbols of interest: the `FormWatcher` -- a reactive dictionary that reads a form and contains a key per named field for the form. Secondly a `{{#WatchedForm}}` helper that creates a `<form>` tag and wires a watcher up to it.

So, if you attach a `formWatcher` to the template instance (see above), you can wire it up with:

```
{{#WatchedForm class="foo" formWatcher=template.formWatcher}}
  <input name="title" value="{{title}}">
  <input name="description" value="{{description}}">
{{/WatchedForm}}
```

This form will add two values to the watcher, which will reactively update as the user modifies the form. If you call `this.formWatcher.all()`[1], you'll get back `{title: 'xxx', description: 'yyy'}`. No attempt is made to "objectize" the result -- it is a simple key-value object (appropriate to pass into `LocalCollection._modify(doc, {$set: ...});`).

## Non form document state

If you want to store state on your edited document that doesn't correspond to a form field (e.g. information returned from embedly on flips edit), then the standard pattern is to use a `CheckedReactiveDict` (a reactive dict with a schema):

```
Template.X.created = function() {
  // note which fields on the form you'll be setting and their default values
  this.flipState = new CheckedReactiveDict(
    {content: {type: 'text', text: {}}, 
    {content: Flips.ContentSchema}
  );
}
```

## Using current document state

You'll commonly need to drive UI based on the current state of the document being edited. This'll be a composite of the initial state of the document (the data context of the page), the current state of the form, and any extra state you've set.

The pattern to make this available is to add a "current doc" function to the template:

```
Template.X.created = function() {
  var self = this;

  self.currentFlip = function() {
    var flip = EJSON.clone(Blaze.getData(self.view));
    // first apply the flip state
    LocalCollection._modify(flip, {$set: self.flipState.all()});
    // then apply the form state
    LocalCollection._modify(flip, {$set: self.formWatcher.all()});
    return flip;
  }
}
```

Then e.g. `{{template.currentFlip.title}}` can be used where-ever on the page safe in the knowledge that the intended title is displayed.

When the form is submitted, it's `template.currentFlip()` that you want to use.

## Passing state into child templates.

If child templates are going to read an set state, make it explicit and pass the state in. So you can write

```
{{> subtemplate parent=template}}

Template.subTemplate.created = function() {
  // grab whichever state fields the subtemplate needs to access
  this.flipState = this.data.parent.flipState;
  this.currentFlip = this.data.parent.currentFlip;
}
```

Then you can maintain a consistent API everywhere (always use `template.currentFlip()` for instance).

## Other state on templates

The idea is to make state an explicit API rather than the session which is a nebulous "registry" style set of key-values.

A simple way to do this is to simply use `ReactiveVar`s for the state (XXX: make a `CheckedReactiveVar` so it can be typed).

If you have a few different state vars, it can make sense to use a `CheckedReactiveDict`:

```
Template.X.created = function() {
  this.state = new CheckedReactiveDict({
    recording: false,
    embedlyLoading: false
  }, {recording: Boolean, embedlyLoading: Boolean});
}
```

## Caveats

### Hot Code Reload

Because we are no longer using the session, the state will *not* be impervious to HCR. 

However 
  a) we are moving to a pattern of explicit HCR initiated by the user
  b) we imagine when views have "fields" which allow this more natively, they'll probably migrate across HCR.

### Template instance inside `{{#helpers}}`

Due to https://github.com/meteor/meteor/issues/2923, inside a `{{#helper}}` (e.g. `{{#FormWatcher}}`), `Template.instance()` is wrong in helpers (not event handlers though).

A simple workaround is to set the template instance globally:

```
var template;
Template.X.created = function() {
  template = this;
}

Template.X.helpers({
  template: function() {
    return template;
  }
});
```

It stops more than one of `Template.X` being used but this is fine in most cases.

[1] `.all()` is an `ExtendedReactiveDict` property that `FormWatcher` inherits -- it returns a reactive object with all keys.