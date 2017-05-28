To restore the HDMI output, comment the following lines in config.txt:

```bash
#framebuffer_width=320
#framebuffer_height=240

#dpi_output_format=24595
#hdmi_timings=240 1 10 10 20 320 1 4 2 2 0 0 0 120 0 4800000 1

#enable_dpi_lcd=1
#dpi_group=2
#dpi_mode=87 # HDMI CVT
#display_default_lcd=1
#display_rotate=3

#dtoverlay=gamegirl
```