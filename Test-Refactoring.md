# Highlevel(end-to-end / workflow tests)
* simple_test_mini_stream.f90
* simple_test_simulated_workflow.f90

# IO (files, formats, stacks, STAR/MRC, parallel IO)
* simple_test_imgfile.f90
* simple_test_io.f90
* simple_test_io_parallel.f90
* simple_test_stack_io.f90
* simple_test_mrc_validation.f90
* simple_test_mrc2jpeg.f90
* simple_test_starfile.f90
* simple_test_star_export.f90
* simple_test_inside_write.f90

# Network (sockets, IPC, distributed communication)
* simple_test_socket_client.f90
* simple_test_socket_server.f90
* simple_test_socket_io.f90
* simple_test_socket_comm_distr.f90

# Parallel (OpenMP, OpenACC, coarrays, SIMD)
* simple_test_openmp.f90
* simple_test_openacc.f90
* simple_test_coarrays.f90
* simple_test_simd.f90

# FFT (FFT-based correlation, frequency-domain ops)
* simple_test_phasecorr.f90
* simple_test_order_corr.f90
* simple_test_gencorrs_fft.f90
* simple_test_ft_expanded.f90
* simple_test_eval_polarftcc.f90
* simple_test_polarops.f90
* simple_test_corrs2weights.f90
* simple_test_rank_weights.f90
* simple_test_rotate_ref.f90

# Geometry (orientations, rotations, symmetry, Euler angles)
* simple_test_angres.f90
* simple_test_ori.f90
* simple_test_oris.f90
* simple_test_uniform_euler.f90
* simple_test_uniform_rot.f90
* simple_test_sym.f90

# Masks (masking, segmentation, spatial bounds)
* simple_test_mask.f90
* simple_test_msk_routines.f90
* simple_test_otsu.f90
* simple_test_bounds_from_mask3D.f90
* simple_test_graphene_mask.f90
* simple_test_nano_mask.f90
* simple_test_ptcl_center.f90
* simple_test_image_bin.f90

# Optimize (LBFGS, LP, search strategies)
* simple_test_lbfgsb.f90
* simple_test_lbfgsb_cosine.f90
* simple_test_opt_lp.f90
* simple_test_lplims.f90
* simple_test_lpstages.f90
* simple_test_tree_srch.f90

# Numerics (linear algebra, interpolation, core math)
* simple_test_eigh.f90
* simple_test_kbinterpol_fast.f90
* simple_test_neigh.f90
* simple_test_maxnloc.f90

# Utils (CLI, strings, infrastructure, stats/ML-lite, misc)
* simple_test_cmdline.f90
* simple_test_stringmatch.f90
* simple_test_ansi_colors.f90
* simple_test_units.f90
* simple_test_serialize.f90
* simple_test_install.f90
* simple_test_nice.f90
* simple_test_binoris_io.f90
* simple_test_binoris.f90

# Stats/ML-like
* simple_test_clustering.f90
* simple_test_pca_all.f90
* simple_test_pca_imgvar.f90
* simple_test_class_sample.f90
* simple_test_multinomal.f90
* simple_test_extr_frac.f90
* simple_test_eo_diff.f90
* simple_test_ctf.f90
* simple_test_sp_project.f90 