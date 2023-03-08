### SharpConstraintLayout.Core
SharpConstraintLayout.Core.Benchmark test performance of ConstraintLayout.Core.
- 50 widget in flow
![sharex-20220501140819](https://user-images.githubusercontent.com/17793881/166134468-6e36eab2-d8d3-445d-b658-919449f854ba.png)

- 100 widget in flow
![sharex-20220501140644](https://user-images.githubusercontent.com/17793881/166134473-53c14d32-a351-49e0-bfaa-daa387be8252.png)

- 1000 widget in flow
![sharex-20220501140330](https://user-images.githubusercontent.com/17793881/166134479-8044403f-eb0c-4cbc-9e23-e74395d94701.png)

They are select fast at test. We can see, when have widget too many, android will slow than ios. so we can't use it to make node graphic.
![sharex-20220501171153](https://user-images.githubusercontent.com/17793881/166139658-c77dbc74-30a8-49b9-bdf5-bfd3d901d18e.png)

### SharpConstraintLayout Widget
see https://github.com/xtuzy/SharpConstraintLayout/issues/22

### Summary
On mobile, controls is less(<100), you can use it instead of Grid, RelativeLayout, StackLayout. But you can't  use it instead of [WrapPanel](https://learn.microsoft.com/en-us/windows/communitytoolkit/controls/wrappanel) when it have many controls.

On desktop, if you want create ui like VisualStudio, it is suitable as root layout to manage components.