This page contains some information about how to use `gaplint` in Vim using [Syntastic](https://github.com/vim-syntastic/syntastic).

1. Install `gaplint` from the source or using `pip install gaplint` (this requires `gaplint` version 1.0.2 or higher). If this fails, try `pip3 install gaplint`.

2. Set up [Ale](https://github.com/dense-analysis/ale) by following their
[installation instructions](https://github.com/dense-analysis/ale#installation).

3. Do `mkdir -p ~/.config/nvim/ale_linters/gap`

4. Download the file [gaplint.vim](https://gist.github.com/james-d-mitchell/22e3f9e9307d40069b98680b0ddbe046) and put it inside the folder `~/.config/nvim/ale_linters/gap`

5. Add the directory `ftdetect` to your `~/.config/nvim` directory (if it doesn't already exist) `mkdir ~/.config/nvim/ftdetect`

6. Download the file [gap.vim](https://gist.github.com/MTWhyte/ceae1e5c5bfc575510e57043e948126f) and put it inside the directory `~/.config/nvim/ftdetect`

9. Restart neovim and `gaplint` should be working.