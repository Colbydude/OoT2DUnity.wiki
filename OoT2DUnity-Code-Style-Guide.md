# OoT2DUnity Code Style Guide

## Example Class
```c#
using System;
using UnityEngine;

[RequireComponent(typeof(SpriteRenderer))]
public class MyMonoBehaviour : MonoBehaviour
{
    // Public, serializable, fields to be modified in the inspector.
    public int foo = 1;
    public bool bar = false;
    public SomeEvent OnFoo; // Events will keep the capital "O" for their names.

    // Public getters/setters.
    public int Bar { get { return bar; } set { bar = value; } }

    // Component references. Prefixed with "m_".
    protected SpriteRenderer m_SpriteRenderer;

    // Private members.
    private int bar;
    private int bat;

    #region Unity MonoBehaviour Event Handlers
    void Awake()
    {
        m_SpriteRenderer = GetComponent<SpriteRenderer>();
    }

    void Update()
    {
        // ...
    }
    #endregion

    #region Methods
    /// <summary>
    /// Description.
    /// </summary>
    /// <param name="vector">Param description.</param>
    public void Baz(Vector2 vector)
    {
        // ...
    }

    /// <summary>
    /// Description.
    /// </summary>
    private void Bat()
    {
        if (bar == false) {
            // ...
        }

        // ...
    }
    #endregion
}
```

## Details
- Using statements should be in alphabetical order.
- Members should be ordered as:
  - `public`
  - `public { get; set; }`
  - `protected`
  - `private`
- Public fields can be specified in order of relevance/convenience.
- Remaining members should be in alphabetical order.
- Unity Event Handlers should have `Awake()` and/or `Start()` (since they're basically constructors) at the top, with the following handlers in alphabetical order.
- Unity Event Handlers can implicitly imply `private` for quick identification.
- Methods should have a curly brace on a new line, while blocked statements in methods should have curly braces on the same line.
- `#region` tags showcased in the example class are optional.
- Methods should be ordered as:
  - `public`
  - `protected`
  - `private`
- Methods can be grouped based on functionality and convenience to override the previous order, but should ideally be grouped in `#region` tags.
- Soft line-width of 120 characters.
- Indentation of 4 spaces.