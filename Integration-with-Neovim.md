# Install Perl LSP server
Install the server locally by following instructions in README.md

# Install Neovim LSP client
You can basically install any Neovim LSP client, but I am going to list down the one I personally tried
[autozimu/LanguageClient-neovim](https://github.com/autozimu/LanguageClient-neovim)

# Configure Neovim settings(in `init.vim`) to enable Perl LSP
```
" Inform the LSP client about Perl LSP server
let g:LanguageClient_serverCommands = {
  \ 'perl': ["<LSPServerRootDir>\bin\slp.pl"],
  \ }
augroup FileType perl
    " AutoStart Language Server
    let g:LanguageClient_autoStart=1
    " Rename variable
    nnoremap <leader>lr :call LanguageClient_textDocument_rename()<CR>
    " Format file using Perl Tidy
    nnoremap <leader>lf :call LanguageClient_textDocument_formatting()<CR>
    " Goto definition, currently only support variables
    nnoremap <leader>ld :call LanguageClient_textDocument_definition()<CR>
augroup END
```