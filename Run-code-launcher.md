`:RunCodeLauncher` is a command that helps manage custom commands powered by this plugin. The launcher is built as a [telescope](https://github.com/nvim-telescope/telescope.nvim) extension. This can be used to quickly create/edit/delete custom commands that you want to run while writing code. For example, running tests, compiling, running linters, running the code, etc.

### Usage

1. Make sure that you have the [telescope](https://github.com/nvim-telescope/telescope.nvim) plugin installed -- (here's [how to install it](https://github.com/nvim-telescope/telescope.nvim#installation))

2. Run the command `:RunCodeLauncher`. This will launch a telescope interface to manage custom commands. Here you can add/edit/remove custom commands. If you are running this for the first time, you will have no custom commands. So, just type an alias you want for the custom command and hit enter
![image](https://user-images.githubusercontent.com/11977524/182012731-1081d056-da35-4d1f-b5c7-ac1dd2b3d382.png)

3. This will open a new buffer where you can type in the command you want to run and save it. Saving will automatically close the buffer
![image](https://user-images.githubusercontent.com/11977524/182012757-707ab4b6-cda0-49a9-bba9-352feec47004.png)

4. Run `:RunCodeLauncher` again. Now you will be able to see the new command you just created. Navigate to that using either arrows or any key bindings you have set to navigate telescope. Once you navigate to the command, hit enter. This will execute the command and print the output as a `message` (displayed at the bottom. [Refer docs](https://neovim.io/doc/user/message.html))
![image](https://user-images.githubusercontent.com/11977524/182012794-741bae14-22db-48dd-b896-656177dee5fd.png)

    _output_

    ![image](https://user-images.githubusercontent.com/11977524/182012800-bd1971b1-aa55-469f-93c4-fb5d8bb288ca.png)

5. Run `:RunCodeLauncher` again. Now navigate to the same command and press `ctrl-e`. This will open up the command editing buffer again where you can edit the command to run and save

6. You can add as many custom commands as you want. Typing an alias that doesn't already existing and hitting enter in the telescope interface will create new command (like step 2)

7. When you have multiple custom commands, you can start typing in the telescope interface to search through the aliases

8. You can delete a custom command by navigating to the alias you want to delete and pressing `ctrl-d`