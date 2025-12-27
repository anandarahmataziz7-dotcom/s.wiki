Pada chname.c fungsi diubah dari:

pri16 chname(
    pid32     pid,        /* ID of process to change */
    pri16     newprio     /* New priority */
)

menjadi

pri16 chname(
    pid32     pid,        /* ID of process to change */
    char      *newname,
    uint32    namelen
)
