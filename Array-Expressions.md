# Forward

In an array that will be used by an array helper, you can put an ArrayExpression in the place of a literal value. When "parse" is called on that value the ArrayExpression will be evaluated to return a result instead of using it as a literal value.

## The Basics
ArrayExpressions can be created as objects like so:

```
new ClosureArrayExpression(function ($extra, ArrayHelper $arrayHelper) {
    return ($arrayHelper instanceof ArrayHelper && is_array($extra));
});
```

However, you can also use the ArrayExpressionBuilder for a more convenient way to build your expressions.

```
ArrayExpressionBuilder::closure(function ($extra, ArrayHelper $arrayHelper) {
    return ($arrayHelper instanceof ArrayHelper && is_array($extra));
})
```
##Types of Expressions

The following types of ArrayExpressions are available:

```
new ArrayInheritanceArrayExpression($array);
new ArrayPathArrayExpression($array);
new ClosureArrayExpression($closure);
new StringPathArrayExpression($string);
new TemplateArrayExpression($string);

```

See the [ArrayHelpers](https://github.com/tempestwf/tempest-tools-common/wiki/ArrayHelpers) for more details on how the expressions work. 