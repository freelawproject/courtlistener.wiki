## Table of Contents

- [Incremental Approach](#Incremental-Approach)
    - [How to toggle new templates in dev](#Using-the-waffle-flag-in-dev-how-to-toggle-new-templates)
- [TailwindCSS Overview](#TailwindCSS)
    - [Tailwind summary](#TailwindCSS-Summary)
- [Django Cotton Overview](#Django-Cotton)
    - [Django Cotton Conventions](#Django-Cotton-Conventions)
    - [Component Attributes](#Component-Attributes)
    - [Slots](#Slots)
    - [Component Library](#Component-Library)
    - [Django Cotton Summary](#Django-Cotton-Summary)
- [AlpineJS Overview](#AlpineJS)
    - [Alpine Conventions](#Alpine-Conventions)
    - [Defining an Alpine section](#Defining-an-Alpine-section)
    - [Usage restrictions](#Usage-restrictions)
    - [Types of scripts](#Types-of-Alpine-Scripts)
    - [Plugins](#Alpine-plugins)
      - [Components](#Component-scripts)
      - [Composables](#Composables)
    - [Alpine Summary](#Alpine-Summary)
- [tl;dr](#tldr)

---

## Overview

CourtListener is currently undergoing a comprehensive redesign of the entire front-end, with the main goal of improving user experience by enhancing both visual design and overall accessibility.

To do this, we're using an incremental approach by rolling out new pages one at a time behind a [waffle][w] flag (`use_new_design`). This means you can only see redesigned pages as they are created if we have opted you into this waffle. If you have the waffle enabled, using CourtListener becomes more difficult, since some pages will be upgraded and others will not.

This is also an opportunity to improve DX and modernize our frontend stack, which is why we're using entirely different tools from those in current templates. Instead of using Bootstrap, DTL includes, and a lot of custom CSS, we're now using [Tailwind CSS][tw] for styling, [Django Cotton][cotton] for components (which means we're *not* using `includes` anymore), and [AlpineJS][alpine] for interactivity (so no more jQuery! 🎉). In this wiki you will find an explanation of how we're using each of these tools, and the reasoning behind it.

| For...                     | We now use...                                     |
| -------------------------- | ------------------------------------------------- |
| Styling                    | TailwindCSS [(jump to section)](#TailwindCSS)     |
| Making reusable components | Django Cotton [(jump to section)](#Django-Cotton) |
| Interactivity              | AlpineJS [(jump to section)](#AlpineJS)           |

##### IMPORTANT
This new stack means we now STOP using some tools from the old templates. In particular, and following [RFC2119][rfc-2119]:
- New templates MUST NOT use jQuery, Bootstrap, Font Awesome, React.
- New templates SHOULD NOT use includes.

[w]: https://waffle.readthedocs.io/en/stable/
[tw]: https://v3.tailwindcss.com/docs/utility-first
[cotton]: https://django-cotton.com/
[alpine]: https://alpinejs.dev/start-here
[rfc-2119]: https://datatracker.ietf.org/doc/html/rfc2119

---

## Incremental Approach

The incremental roll-out is managed transparently by the `IncrementalNewTemplateMiddleware`, which checks the waffle flag and if enabled, swaps the old template with the new one. To do this, we append `v2_` to the name of the template _exactly as it's referenced in the **view**_, which means if the template is referenced as `"help/index.html"`, then the new template should be in `"v2_help/index.html"`, **not** `"help/v2_index.html"`. Please keep in mind new templates should extend from `new_base.html` instead of `base.html` to use the new stack and design pattern!

To help ensure the old and new templates remain in sync, we include a prominent notice at the very top of the legacy templates as we include their new version. This alerts devs that any new changes to templates must be completed in both versions. Use the following format, updating the path to match the new template:

<details>
<summary>Notice</summary>

```html
{% comment %}  
╔═════════════════════════════════════════════════════════════════════════╗
║                               ATTENTION!                                ║  
║ This template has a new version behind the use_new_design waffle flag.  ║  
║                                                                         ║  
║ When modifying this template, please also update the new version at:    ║  
║ cl/simple_pages/templates/v2_help/alert_help.html                       ║  
║                                                                         ║  
║ Once the new design is fully implemented, all legacy templates          ║  
║ (including this one) and the waffle flag will be removed.               ║  
╚═════════════════════════════════════════════════════════════════════════╝  
{% endcomment %}
```

</details>

### Using the waffle flag in dev: how to toggle new templates

Waffle flags are instances of the `Flag` model, which has its own admin page (`/admin/waffle/flag`). When you load any page in CourtListener in your dev environment for the first time, Waffle automatically creates the flag in a disabled state if no flag with the same name existed in your DB already. This means you need to manually enable the flag to see new templates.

To turn new templates on, you simply need to modify the flag with the name `use_new_design` if it was created by Waffle, or create it yourself in an enabled state. Waffle flags allow for many different settings, but using the `everyone` field overrides all other options and enables/disables the flag for all users, so simply toggling that field is enough to change between old and new templates.

![Screenshot from 2025-07-03 15-26-40](https://github.com/user-attachments/assets/1c6c3010-6315-40f9-b44e-bea965de7513)

With the above configuration you'll see old templates only.

You can also create/update the flag from the Django shell. For example, to enable an existing flag run `python manage.py shell_plus` then:

```python
flag = Flag.objects.get(name="use_new_design")
flag.everyone = True
flag.save()
```

[waffle-settings]: https://github.com/freelawproject/courtlistener/blob/main/cl/settings/third_party/waffle.py

---

## ⚠️ Legacy Template Compatibility

The new frontend stack **only works in templates that extend `new_base.html`**. Legacy templates (those extending `base.html`) do not have the infrastructure to support these tools:

| What's missing in `base.html` | Impact |
|-------------------------------|--------|
| Tailwind CSS stylesheet | Tailwind utility classes won't render — elements will be unstyled or broken |
| Alpine.js script | Any Alpine-powered interactivity (e.g. copy-to-clipboard, dropdowns) will silently fail |
| `{% require_script %}` tag support | Alpine component/plugin scripts won't be injected |

### What this means in practice

- **Do not use Cotton components in legacy templates.** Many Cotton components depend on Alpine and/or Tailwind. Even if a component appears to render, interactive features will be broken and styling will be wrong.
- **Do not use Tailwind classes in legacy templates.** They won't be compiled or applied.
- **Do not use `{% require_script %}` in legacy templates.** It's a no-op outside of `new_base.html`.

If you need similar functionality in a page that hasn't been redesigned yet, use the existing stack (Bootstrap, jQuery, DTL includes) until that page is migrated to the new design. As a last resort, you can also make sure to include required scripts/styles manually (e.g. [contact form][contact-form]), but for the most part you'll want to avoid doing this.

### How to tell which stack a template uses

Check what the template extends:
- `{% extends "base.html" %}` → **Legacy.** Use Bootstrap, jQuery, includes.
- `{% extends "new_base.html" %}` → **New stack.** Use Tailwind, Alpine, Cotton.

[contact-form]: https://github.com/freelawproject/courtlistener/blob/main/cl/simple_pages/templates/contact_form.html

---

## New Stack

### TailwindCSS

To keep styles consistent across the entire site and make development easier, we now use [TailwindCSS][tw] instead of custom CSS in `override.css`. This means any new templates must NOT contain any custom CSS from `override.css`, as that file is not included in the new base template and will eventually be removed once the new design is launched.

All branding values like colors, spacing and fonts should be added to the `tailwind.config.js` file whenever possible, and any other custom styles in the `input.css` file (both files are under `cl/assets/tailwind`). However, it is highly discouraged to create new utility classes unless strictly necessary to prevent the CSS file from growing too much and therefore getting [harder to maintain][maintainability]. In this case, we don't mind some repetition within the same file: we can always use IDE tools like multi-cursor editing.

The way Tailwind generates the final CSS stylesheet is by scanning all the directories included in the `content` section in `tailwind.config.js`. Any classes added in files not tracked by Tailwind will be missed, so make sure the files where you're using Tailwind classes are listed!

This also means the classes **should never be dynamically added** to the HTML. If you do something like `text-greyscale-${this.isActive ? '800' : '400'}`, it will **NOT** be recognized by tailwind. Instead you should do `${this.isActive ? 'text-greyscale-800' : 'text-greyscale-400'}` or some other way in which the full class name is visible before any code execution.

#### Third Party CSS

Some JS libraries require their own stylesheets (e.g. `Flatpickr`). For these cases we have a special directory for upstream code in `/assets/static-global/css/third_party` where third party stylesheets should be saved **unchanged**.

##### Keep in mind
- Any customizations should be in the form of overrides in Tailwind's input file (`/assets/tailwind/input.css`).
- If the third party stylesheet **WILL** be used in every template:
  - Include the non-minified version only.
  - Import the CSS at the top of Tailwind's input file like so: `@import '../static-global/css/third_party/<library_name>.css';`
  - This ensures the CSS is included in Tailwind's bundle and therefore is minified in production.
- If the third party stylesheet **WILL NOT** be used in every template:
  - Include both minified and non-minified versions.
  - Import the CSS only in the templates that require it.
  - Use conditional `<link>` tags in the `head` block of those templates, so the non-minified version is used when `DEBUG=True`, and the minified one otherwise.

#### TailwindCSS Summary

- Include branding values in `tailwind.config.js`.
- Include custom styles in `input.css`, but avoid doing so unless necessary.
- Include files with Tailwind classes in the `content` section of the `tailwind.config.js` file.
- Do not generate classes dynamically, or Tailwind will NOT include them in the final stylesheet.
- Import third party CSS that is used everywhere at the top of Tailwind's input file.

[maintainability]: https://v3.tailwindcss.com/docs/utility-first#maintainability-concerns

---

### Django Cotton

Why use another library for components when we can simply use DTL's `{% include %}` tags, along with the `{% extends %}` and `{% block %}` system? As it turns out, [for a lot of reasons][dtl-limitations]! Some of them are:
- HTML tag-like syntax allows IDE's to recognize components as HTML elements, unlike `{% include %}`.
- Multi-line definition support: this makes development much easier, and is not supported by Django native where you can't have line breaks within tags. Having all attributes visible at once makes it easier to know at a glance what's going on.
- Decouples child and parent templates, unlike the use of `{% block %}` and `{% extends %}` tags which are tightly coupled.
- Named slots.
- [etc][more-cotton]...

For all of these reasons, we are **not** using `includes` anymore! Keep reading below to learn how we're approaching the creation of reusable templates.

[dtl-limitations]: https://github.com/wrabit/django-cotton?tab=readme-ov-file#limitations-in-django-that-cotton-overcomes
[more-cotton]: https://medium.com/@willabbott/introducing-django-cotton-revolutionizing-ui-composition-in-django-ea7fe06156b0

#### Django Cotton Conventions

To create a component, save the HTML under `cl/APP_NAME/templates/cotton` using snake_case for the filename, for example `my_component.html`. Then, you can call the component using kebab-case prefixed by `c-` from any other template, for example `<c-my-component />`. No need to import it or register anywhere else: Django Cotton picks it up automatically if you follow those conventions.

In general, most reusable components should be included in `cl/assets/templates/cotton`, unless they are only relevant to a specific app in the project, in which case they should be in the appropriate app's templates dir.

#### Component Attributes

Components can declare a [set of attributes][cotton-vars] with or without default values as key-value pairs via the `<c-vars />` tag, that should be placed at the top of a component. Only a single `<c-vars />` tag is supported per component.

[cotton-vars]: https://django-cotton.com/docs/components#vars

```html
{# my_component.html #}

<c-vars title />

<div>
    <h2>{{ title }}</h2>
</div>
```

```html
{# view.html #}

<c-my-component title="What's up!" />
```

Passing an attribute to a component will, by default, treat it as a string. [To pass dynamic data][cotton-dynamic-data], like objects from the view context or other python types like integers or lists, prepend `:` to the attribute name. Note you should not call context variables using curly braces when using this notation: `:some-attr="{{ some_context_var }}"` will not work, do `:some-attr="some_context_var"` instead.

[cotton-dynamic-data]: https://django-cotton.com/docs/components#dynamic-attributes

#### Slots

The default slot is the content provided between the opening and closing tag of the component. This content will be provided as `{{ slot }}` to the component. More complex components can contain multiple slots using [named slots][cotton-named-slots]: in your component definition use `{{ some_slot_name }}`, and include the content inside `<c-slot name="some_slot_name">Some content</c-slot>`, which should be a direct child of the component call.

Putting it all together in one example:

```html
{# my_component.html #}

<c-vars some_list title="Hello!" />

<section>
    <h2>{{ title }}</h2>
    <div>{{ slot }}</div>
    <ul>
        {% for item in some_list %}
            <li>{{ item }}</li>
        {% endfor %}
    </ul>
    <div>{{ slot_name }}</div>
</section>
```

```html
{# view.html #}

<c-my-component
    title="This title overrides the default Hello!"
    :some_list="['first', 'second']"
>
    This content will be included in the first div
    <c-slot name="slot_name">Some content in the bottom div</c-slot>
</c-my-component>
```

For more advanced uses, please refer to Cotton's [docs][cotton] and [README][cotton-readme].

[cotton-named-slots]: https://django-cotton.com/docs/components#named-slots
[cotton-readme]: https://github.com/wrabit/django-cotton

#### Component Library

We made a [Component Library][library], and we want to keep it updated, so all new components should introduce a new entry in the library with the same four sections as all other entries: "Demo", "Props", "Slots" and "Code". Please include all four even if one or more are empty; this makes it explicit that they are indeed empty and not just missing.

The "Demo" section is to display the component in action, hopefully in a way that showcases most if not all of its features.

The "Props" section lists all component attributes declared in `<c-vars />`, with an "Optional" label when appropriate, and with a concise description of what it is and how to use it.

The "Slots" section lists all slots available within the component. Most components will only have a [default slot][cotton-components] or even none at all.

The "Code" section provides the actual code for the component Demo. Refer to other entries in the library for syntax, but note that you want to use HTML entities for reserved characters: for example, use `&lt;` instead of `<`, and `&gt;` instead of `>`.

[library]: https://www.courtlistener.com/components/
[cotton-components]: https://django-cotton.com/docs/components

#### Django Cotton Summary

- Components should be placed in the `templates/cotton` folder.
- Component filenames use snake_case, for example `my_component.html`.
- Components are called using kebab-case prefixed by 'c-', for example `<c-my-component />`.
- Declare component attributes with a single `<c-vars />` at the top of the component.
- Prepend ':' to the attribute name to pass dynamic data.
- Named slots are called with `<c-slot name="SLOT_NAME">Your content here</c-slot>`.
- Add all components to the Component Library.

---

### AlpineJS

AlpineJS is a lightweight framework that provides an easy and powerful way to sprinkle some JavaScript into your templates, so you can build reactive UI's that the users can interact with. Under the hood, Alpine [uses Vue's reactivity engine][alpine-reactivity], and you can read more about it [here][vue-reactivity].

Please note that since we're now using Alpine, we will not be using jQuery anymore nor `base.js`. These will eventually be removed from the repo!

[alpine-reactivity]: https://alpinejs.dev/advanced/reactivity
[vue-reactivity]: https://vuejs.org/guide/extras/reactivity-in-depth

#### Alpine Conventions

- Always use the `x-` prefixed directives to make it explicit that it's an Alpine-managed attribute.
	- Use `x-on:click` instead of `@click`.
	- Use `x-bind:something` instead of `:something`.

#### Defining an Alpine section

Alpine does not operate over the entire DOM, so we need to explicitly define some chunk of HTML as an Alpine section. This is what the [`x-data` directive][alpine-data] is for. You can use a bare `x-data`, or reference some `Alpine.data(...)` reusable context by passing the Alpine data context name like so: `x-data="dataContextName"`.

```js
document.addEventListener('alpine:init', () => {
    Alpine.data('dropdown', () => ({
        open: false,
        toggle() {
            this.open = ! this.open
        },
    }));
});
```

```html
<div x-data="dropdown">
    <button @click="toggle">...</button>
    <div x-show="open">...</div>
</div>
```

Note that inside our `Data` object, `this` refers to the context instance initialized by the closest parent that has an `x-data` directive. In it, you can access:
- `this.$el`: the HTML element that is calling the property
- `this.$root`: the parent element that initialized the context (the closest one with `x-data`)
- `this.$nextTick`: a method that lets you execute an expression *after* Alpine has made its reactive DOM updates. To understand why this can be useful, see an example [here][next-tick].
- Lots more! You can find them in the same link.

[alpine-data]: https://alpinejs.dev/globals/alpine-data
[next-tick]: https://alpinejs.dev/magics/nextTick

#### Usage restrictions

CourtListener has very strict CSP, so we can have **no inline JavaScript** at all; this means we need to use a special Alpine build that is [CSP-friendly][alpine-csp]. Sadly, and this is **very** important: **virtually all Alpine docs use inline JavaScript for examples, so most of them will NOT be applicable to our codebase**! But if we can't use inline JavaScript, how are we supposed to sprinkle the JavaScript into the template!? Good question! We have to reference any variables or methods *by key*. The above example is valid with the CSP-friendly build, but the snippet below is not:

```html
<span x-data="{ enabled: false }">
    <button @click.prevent="enabled = !enabled">Toggle</button>
    <template x-if="enabled">
        <span x-data="timer" x-text="counter"></span>
    </template>
</span>
```
 
 What's problematic here is the `{ enabled: false }` and `enabled = !enabled` bits, because these are not plain keys but rather JS that needs to be parsed, which is disallowed [for security reasons][csp]. In contrast, nested properties accessed using the dot notation **are** allowed.

This results in a more verbose codebase with a bit more boilerplate, but it also means we keep concerns neatly separated: our templates are only markup, declaring *what* is in our document, while the scripts declare *how it works*.

**Warning:** Some core Alpine features require `usafe-eval` so they [are not supported in CSP-friendly build][unsupported], including `x-model` and `x-modelable`. This is unfortunate, but we've decided to live with it and lean on `data-` attributes and events to achieve two-way binding.

[alpine-csp]: https://alpinejs.dev/advanced/csp
[csp]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP
[unsupported]: https://github.com/alpinejs/alpine/discussions/3996

#### Types of Alpine Scripts

There's 3 types of Alpine scripts:

| Type        | Location                                        | Description                                                                                         |
| ----------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Plugins     | `cl/assets/static-global/js/alpine/plugins`     | Provided by AlpineJS to extend it beyond the default built-in features.                             |
| Components  | `cl/assets/static-global/js/alpine/components`  | Custom scripts for a specific Cotton component.                                                     |
| Composables | `cl/assets/static-global/js/alpine/composables` | Reusable functions that encapsulate stateful logic, but are not specific to a particular component. |

Out of all 3 types, only Components and Composables are custom code, while Plugins are provided by Alpine. To write custom scripts that Alpine picks up on, we add event listeners for the `alpine:init` event that is fired by Alpine after initializing, and we include any Alpine code in the event callback:

```js
document.addEventListener('alpine:init', () => {
    ​￼​￼Alpine.store('darkMode', false);
});
```

[composables]: https://vuejs.org/guide/reusability/composables#what-is-a-composable

##### Alpine plugins

Alpine provides some plugins that extend the functionality of the core framework, like [Intersect][intersect], [Focus][focus], and [Collapse][collapse]. These are *not* included by default, so whenever a component or template requires them, they should be explicitly injected using the `require_script` template tag (`cl/custom_filters/templatetags/component_tags.py`):

[intersect]: https://alpinejs.dev/plugins/intersect
[focus]: https://alpinejs.dev/plugins/focus
[collapse]: https://alpinejs.dev/plugins/collapse

```html
{% load component_tags %}
{% require_script "js/alpine/plugins/intersect@3.14.8" defer=True %}

{# Now you can use the intersect directive: #}

<div x-intersect="someCallback">...</div>
```

Despite not being included in the above snippet, Alpine directives cannot be used if no parent element has `x-data` defined. You can also add `x-data` to the element itself, which should also work. Just remember: if your Alpine code isn't running at all, this may be why, so check if you're exposing your HTML section to Alpine correctly.

When injecting the plugins with `require_script`, do NOT include the file extension (see example above). This is important so Django only uses the non-minified version when `DEBUG=True`. Plugins also need to be deferred, so don't forget to add `defer=True`.

As stated above, Alpine plugins are not custom code, but we keep them in our assets to serve them ourselves without relying on a third-party CDN. If you need to use a plugin that we haven't included yet, please keep in mind the following:
- Save the files in `cl/assets/static-global/js/alpine/plugins`.
- Add both the minified and non-minified versions and follow conventions: pluginname@X.X.X.min.js for the minified version, and pluginname@X.X.X.js for the non-minified one, both in the same `alpine/plugins` directory.

##### Component scripts

Any JS that is specific to one of our Cotton Components should live in a separate JS file with the same name as said component, and it should be saved under `cl/assets/static-global/js/alpine/components`.

For example, the JS script for `cl/assets/templates/cotton/my_component.html` should be under `cl/assets/static-global/js/alpine/components/my_component.js`.

```js
// cl/assets/static-global/js/alpine/components/my_component.js

document.addEventListener('alpine:init', () => {
    ​￼Alpine.data('myComponent', () => ({
        someTitle: 'This will show first',
        changeTitle() {
            this.someTitle = 'New title!';
        },
    }));
});
```

Then, we simply inject the script in our component definition like so:

```html
{# cl/assets/templates/cotton/my_component.html #}

{% load component_tags %}
{% require_script "js/alpine/components/my_component.js" %}

<div x-data="myComponent">
    <h2 x-text="someTitle"></h2>
    <button type="button" x-on:click="changeTitle">Change it!</button>
</div>
```

##### Composables

These are simple utilities that encapsulate some logic for a specific thing. To date, the ones we have are:

- `clipboard.js` to copy some content to the clipboard.
- `focus.js` to handle focus programmatically.
- `intersect.js` to detect when an element is visible.

To use them, we simply inject them:

```html
{% load component_tags %}
{% require_script "js/alpine/composables/clipboard.js" %}
```

Now we can add the appropriate `x-data` context name to an element to expose the composable to it and all its children, like so:

```html
{% load component_tags %}
{% require_script "js/alpine/composables/focus.js" %}

<div x-data="focus">
    <div x-on:keyup.right="focusNext">
        <button>First</button>
        <button>Second</button>
    </div>
</div>
```

#### Alpine Summary

- First and foremost: CSP-friendly build means **no inline JavaScript**! This means:
    - The examples in Alpine's docs won't work in our setup :(
    - Always reference JS entities with plain keys from Alpine objects declared in separate scripts.
- Inject scripts using the `require_script` template tag.
    - Plugins injected this way should NOT include the file extension and SHOULD be deferred (`defer=True`).
- Keep it explicit: Always use the `x-` prefix for any and all Alpine attributes and directives.
    - Use `x-on:click` instead of `@click`.
    - Use `x-bind:something` instead of `:something`.
- Expose a section of the DOM to Alpine by using `x-data`.

---

## tl;dr

| TailwindCSS                                                                                     |
| ----------------------------------------------------------------------------------------------- |
| Include branding values in `tailwind.config.js`.                                                |
| Include custom styles in `input.css`, but avoid doing so unless necessary.                      |
| Include files with Tailwind classes in the `content` section of the `tailwind.config.js` file.  |
| Do not generate classes dynamically, or Tailwind will NOT include them in the final stylesheet. |

| Django Cotton                                                                              |
| ------------------------------------------------------------------------------------------ |
| Components should be placed in the `templates/cotton` folder.                              |
| Component filenames use snake_case, for example `my_component.html`.                       |
| Components are called using kebab-case prefixed by 'c-', for example `<c-my-component />`. |
| Declare component attributes with a single `<c-vars />` at the top of the component.       |
| Prepend ':' to the attribute name to pass dynamic data.                                    |
| Named slots are called with `<c-slot name="SLOT_NAME">Your content here</c-slot>`.         |
| Add all components to the Component Library.                                               |

| AlpineJS                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------- |
| First and foremost: CSP-friendly build means **no inline JavaScript**! So remember the examples in Alpine's docs won't work in our setup. |
| Inject scripts using the `require_script` template tag. When injecting plugins, do not include the file extension.                        |
| Keep it explicit: Always use the `x-` prefix for any and all Alpine attributes and directives.                                            |
| Expose a section of the DOM to Alpine by using `x-data`.                                                                                  |
