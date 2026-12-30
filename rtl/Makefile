# MGPU-32 RTL: lint and file lists. Simulation is driven from pytest (tests/rtl).
VERILATOR ?= ../tools/verilator.sh

PKG    := pkg/mgpu_isa_pkg.sv pkg/mgpu_fp_pkg.sv pkg/mgpu_core_pkg.sv
COMMON := common/mgpu_pipe.sv common/mgpu_ram.sv
UNITS  := units/mgpu_round.sv units/mgpu_int_lane.sv units/mgpu_valu.sv \
          units/mgpu_fpu_lane.sv units/mgpu_fpu.sv \
          units/mgpu_sfu_rom.sv units/mgpu_sfu_lane.sv units/mgpu_sfu.sv
CORE   := core/mgpu_decode.sv core/mgpu_srf.sv core/mgpu_vrf.sv core/mgpu_vexec.sv \
          core/mgpu_fetch.sv core/mgpu_salu.sv core/mgpu_agen.sv core/mgpu_lsu.sv \
          core/mgpu_core.sv
TOPLV  := top/mgpu_host_regs.sv top/mgpu_dispatcher.sv top/mgpu_mem_arbiter.sv \
          top/mgpu_atomic_unit.sv top/mgpu_axil_csr.sv top/mgpu_top.sv top/mgpu_gpu.sv
TOPS   := mgpu_pipe mgpu_valu mgpu_fpu mgpu_sfu mgpu_decode mgpu_srf mgpu_vrf mgpu_vexec mgpu_fetch mgpu_salu mgpu_agen mgpu_lsu mgpu_core \
          mgpu_host_regs mgpu_dispatcher mgpu_mem_arbiter mgpu_atomic_unit mgpu_axil_csr mgpu_top mgpu_gpu

SOURCES = $(wildcard $(PKG)) $(COMMON) $(wildcard $(UNITS)) $(wildcard $(CORE)) $(wildcard $(TOPLV))

.PHONY: lint files
lint:
	@for top in $(TOPS); do \
	  ls common/$$top.sv units/$$top.sv core/$$top.sv top/$$top.sv 2>/dev/null | grep -q . \
	    || { echo "lint: no source file for $$top" >&2; exit 1; }; \
	  echo "lint $$top"; \
	  $(VERILATOR) --lint-only -Wall --top-module $$top $(SOURCES) || exit 1; \
	done

files:
	@echo $(SOURCES)
