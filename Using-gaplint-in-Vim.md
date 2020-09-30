This page contains some information about how to use `gaplint` in Vim using [Syntastic](https://github.com/vim-syntastic/syntastic).

1. Install `gaplint` from the source or using `pip install gaplint` (this requires `gaplint` version 1.0.2 or higher). If this fails, try `pip3 install gaplint`.

2. Set up [Syntastic](https://github.com/vim-syntastic/syntastic) by following their
[installation instructions](https://github.com/vim-syntastic/syntastic#installation).

3. Do `mkdir ~/.vim/bundle/syntastic/syntax_checkers/gap`

4. Download the file [gaplint.vim](https://gist.github.com/james-d-mitchell/7eccd42562abf3401b192cf2626725a0) and put it inside the folder `~/.vim/bundle/syntastic/syntax_checkers/gap`

5. Add the following lines to your `.vimrc` file
~~~~
let g:syntastic_gap_gaplint_exec = 'gaplint'
let g:syntastic_gap_checkers = ['gaplint']
~~~~

6. Add the directory `ftdetect` to your `.vim` directory (if it doesn't already exist) `mkdir ~/.vim/ftdetect`

7. Download the file [gap.vim](https://gist.github.com/MTWhyte/ceae1e5c5bfc575510e57043e948126f) and put it inside the directory `~/.vim/ftdetect`

9. Restart Vim and `gaplint` should be working. 
