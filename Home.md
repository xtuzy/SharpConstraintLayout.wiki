Welcome to the SharpConstraintLayout wiki! There have some document about api.
## Use ConstraintSet or NewApi？
Because i don't want support motionlayout at WPF, i just need more easy code to write constraint.

In Android, ConstraintSet like a state, it need apply to ConstraintLayout. In WPF, i use Action to replace it, ConstraintSet just a tool to set Constraint for ConstraintLayout, no state, you can use Action to save state.

NewApi more simple, code little, i will add more func at it,  a truth is that i want delete ConstraintSet.
## How to use at ListView
If the count of items is little, you can create ConstraintLayout as item and listView.Items.Add(item), see [ListViewNestConstraintTest](https://github.com/xtuzy/SharpConstraintLayout/blob/0c9aff4a7f868e37afd61e98f43dcd0245f1b933/SharpConstraintLayout.Example.Reload/ComplexLayoutTestWindow.xaml.cs#L593)

If count is big, you can create Custom Control, use ConstraintLayout as its Content, then add other control to ConstraintLayout, create some DependencyProperty, then you can use the custom control in DataTemplate of ListView at xaml. see [ScrollTestWindow](https://github.com/xtuzy/SharpConstraintLayout/blob/master/SharpConstraintLayout.Example.Reload/ScrollTestWindow.xaml.cs)
