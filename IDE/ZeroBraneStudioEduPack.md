ZeroBraneStudioEduPack

to modify a key mapping; see the full list of IDs in src/editor/keymap.lua

ide.config.keymap = {
    [ID.COMMENT]          = "Ctrl-/",
}
to set user config

excludelist = {
    ".svn/", ".git/", ".hg/", "CVS/", "*.pyc",
    "*.pyo", "*.exe", "*.dll", "*.obj","*.o",
    "*.a", "*.lib", "*.so", "*.dylib", "*.ncb",
     "*.sdf", "*.suo", "*.pdb", "*.idb", ".DS_Store", 
     "*.class", "*.psd", "*.db", "*.meta"
}