This page can be used to share configuration examples, that can be used to integrate vim-airline with other plugins,
or describes special configurations.

Feel free to add your special configuration, if it fixes a need.

## Very basic configuration: get Airline to work at Startup
* Ref: https://github.com/vim-airline/vim-airline/issues/4
* The one-line setting:
```
set laststatus=2
```


## Integration with [vim-obsession](https://github.com/tpope/vim-obsession)
Prepend a '$' when obsession is enabled ([origin](https://github.com/vim-airline/vim-airline/issues/777#issuecomment-113704356))
```viml
let g:airline_section_z = airline#section#create(['%{ObsessionStatus(''$'', '''')}', 'windowswap', '%3p%% ', 'linenr', ':%3v '])
```

## Overriding the inactive statusline
 `add_inactive_statusline_func` (counterpart to `add_statusline_func`)   can be used to add to (or completely override) the inactive statusline:
```viml
function! Render_Only_File(...)
  let builder = a:1
  let context = a:2

  call builder.add_section('file', '!! %F')

  return 0   " the default: draw the rest of the statusline
  return -1  " do not modify the statusline
  return 1   " modify the statusline with the current contents of the builder
endfunction
call airline#add_inactive_statusline_func('Render_Only_File')
```
More information on the use of the `builder` and `context` arguments can be found in `:help` sections [airline-funcrefs](https://github.com/vim-airline/vim-airline/blob/master/doc/airline.txt#L784) and [airline-pipeline](https://github.com/vim-airline/vim-airline/blob/master/doc/airline.txt#L819).

### A different example: Add the window number in front of the mode
```viml
function! WindowNumber(...)
    let builder = a:1
    let context = a:2
    call builder.add_section('airline_b', '%{tabpagewinnr(tabpagenr())}')
    return 0
endfunction

call airline#add_statusline_func('WindowNumber')
call airline#add_inactive_statusline_func('WindowNumber')
```
That will look like this (note however that the tagbar extension does not apply the inactive funcref, because
it handles setting the statusline itself.
![2017-01-07 6 07 40](https://cloud.githubusercontent.com/assets/196861/21740970/7e242c6a-d504-11e6-8683-89699c243e32.png)

## Human readable Line number (with thousands separators)
This adds comma as thousands separator to the line number (issue [#1382](https://github.com/vim-airline/vim-airline/issues/1382))
```viml
function! MyLineNumber()
  return substitute(line('.'), '\d\@<=\(\(\d\{3\}\)\+\)$', ',&', 'g'). ' | '.
    \    substitute(line('$'), '\d\@<=\(\(\d\{3\}\)\+\)$', ',&', 'g')
endfunction

call airline#parts#define('linenr', {'function': 'MyLineNumber', 'accents': 'bold'})

let g:airline_section_z = airline#section#create(['%3p%%: ', 'linenr', ':%3v'])
```