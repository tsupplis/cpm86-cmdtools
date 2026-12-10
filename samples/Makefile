BIN2CMD ?= pcdev_bin2cmd
CMDINFO ?= pcdev_cmdinfo

all: msdos.com mscpm86.cmd drcpm86.cmd drcpm86m.cmd drcpm86d.cmd

mscpm86.cmd:  mscpm86.com
	$(BIN2CMD) $< $@
	$(CMDINFO) mscpm86.cmd

drcpm86.cmd: drcpm86.obj
	pcdev_linkcmd drcpm86
	$(CMDINFO) $@

drcpm86m.cmd: drcpm86.com
	# The DR object includes the 100h origin padding.
	$(BIN2CMD) -n $< $@

drcpm86d.cmd: drcpm86d.obj
	pcdev_linkcmd drcpm86d
	$(CMDINFO) $@

%.obj: %.a86
	pcdev_rasm86 $<
	test -f $@

%.com: %.exe
	pcdev_exe2bin $< $@
	@echo "";[ -f $@ ]

%.obj: %.asm
	pcdev_masm $<,$@,,nul
	@echo "";[ -f $@ ]

%.exe: %.obj
	pcdev_link $<,$@,,,,

clean:
	rm -f *.map *.lst *.obj *.exe *.com *.cmd *.crf



