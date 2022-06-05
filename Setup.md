## Customize prefix

[abolish.vim](https://github.com/tpope/vim-abolish) by tpope uses `cr` as the default prefix for [coercion](https://github.com/tpope/vim-abolish#coercion). In my experience, using `cr` is not compatible with visual mode because it activates the `change` operator. The following is an example of how to set it up with `cr`:

```lua
use { "johmsalas/text-case.nvim",
  config = function()
    require('textcase').setup {
      prefix = "cr"
    }
  end
}
```