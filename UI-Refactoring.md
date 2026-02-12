*SIMPLE
         **PROJECT MANAGEMENT
         assign_optics_groups
         export_relion
         export_starproject
         extract_subproj
         import_boxes
         import_cavgs
         import_movies
         import_particles
         import_starproject
         merge_projects
         new_project
         print_project_field
         print_project_info
         prune_project
         replace_project_field
         selection
         update_project
         zero_project_shifts
         **PRE-PROCESSING
         preprocess
         extract
         reextract
         motion_correct
         gen_pspecs_and_thumbs
         ctf_estimate
         pick
         **CLUSTER2D WORKFLOWS
         abinitio2D
         cleanup2D
         cluster2D
         cluster2D_subsets
         cluster_cavgs
         cluster_cavgs_selection
         cluster_stack
         make_cavgs
         map_cavgs_selection
         match_cavgs
         match_stacks
         sample_classes
         select_clusters
         write_classes
         write_mic_filetab
         **AB INITIO 3D RECONSTRUCTION
         abinitio3D
         abinitio3D_cavgs
         estimate_lpstages
         multivol_assign
         noisevol
         **REFINE3D
         refine3D
         refine3D_auto
         reconstruct3D
         postprocess
         automask
         **DENOISING
         icm2D
         icm3D
         ppca_denoise
         ppca_denoise_classes
         ppca_volvar
         **FILTERING
         filter
         uniform_filter2D
         uniform_filter3D
         **GENERAL IMAGE PROCESSING
         binarize
         convert
         ctf_phaseflip
         ctfops
         normalize_
         scale
         stack
         stackops
         **MASKING
         auto_spher_mask
         automask2D
         mask
         **ORIENTATION PROCESSING
         make_oris
         orisops
         oristats
         vizoris
         **PARALLEL UTILITIES
         split_
         split_stack
         **PRINT INFO
         info_image
         info_stktab
         print_dose_weights
         print_fsc
         print_magic_boxes
         **RESOLUTION ESTIMATION
         fsc
         clin_fsc
         **SIMULATION
         pdb2mrc
         simulate_movie
         simulate_noise
         simulate_particles
         **STREAM VALIDATION
         mini_stream
         check_refpick
         **SYMMETRY
         symaxis_search
         symmetrize_map
         symmetry_test
         **VOLUME DOCKING
         dock_volpair
         volanalyze
         **VOLUME PROCESSING
         center
         reproject
         volops
         **MODEL ANALYSIS PROGRAMS
         model_validation

SIMPLE_TEST
        **HIGH-LEVEL
          test_mini_stream
          test_sim_workflow
        **INPUT/OPTPUT:
          test_imgfile
          test_io
          test_io_parallel
          test_stack_io
          test_mrc_validation
          test_mrc2jpeg
          test_starfile
          test_star_export
           test_inside_write
        **NETWORK:
          test_socket_client
          test_socket_server
          test_socket_io
          test_socket_comm_distr
        **PARALLEL
          test_openmp
          test_openacc
          test_coarrays
          test_simd
        **FFT
          test_phasecorr
          test_order_corr
          test_gencorrs_fft
          test_ft_expanded
          test_eval_polarftcc
          test_polarops
          test_corrs2weights
          test_rank_weights
          test_rotate_ref
        **GEOMETRY
          test_angres
          test_ori
          test_oris
          test_uniform_euler
          test_uniform_rot
          test_sym
        **MASKS
          test_mask
          test_msk_routines
          test_otsu
          test_bounds_from_mask3D
          test_graphene_mask
          test_nano_mask
          test_ptcl_center
          test_image_bin
        **OPTIMIZE
          test_lbfgsb
          test_lbfgsb_cosine
          test_opt_lp
          test_lplims
          test_lpstages
          test_tree_srch
        **NUMERICS
          test_eigh
          test_kbinterpol_fast
          test_neigh
          test_maxnloc
        **UTILS
          test_cmdline
          test_stringmatch
          test_ansi_colors
          test_units
          test_serialize
          test_install
          test_nice
          test_binoris_io
        **STATS
          test_binoris
          test_clustering
          test_pca_all
          test_pca_imgvar
          test_class_sample
          test_multinomal
          test_extr_frac
          test_eo_diff
          test_ctf
          test_sp_project

*STREAM
         abinitio2D_stream
         assign_optics
         cluster2D_stream
         gen_pickrefs
         pick_extract
         preproc
         sieve_cavgs

*SINGLE
         **PROJECT MANAGEMENT PROGRAMS
         new_project !REPEATED
         update_project !REPEATED
         print_project_info !REPEATED
         print_project_field !REPEATED
         tseries_import
         import_particles !REPEATED
         tseries_import_particles !REPEATED
         prune_project !REPEATED

         **TIME-SERIES PRE-PROCESSING PROGRAMS
         tseries_make_pickavg
         tseries_motion_correct
         track_particles
         graphene_subtr
         denoise_trajectory

         **PARTICLE 3D RECONSTRUCTION PROGRAMS
         analysis2D_nano
         center2D_nano
         cluster2D_nano
         map_cavgs_selection !REPEATED
         ppca_denoise_classes !REPEATED
         ppca_volvar !REPEATED
         estimate_diam
         simulate_atoms
         refine3D_nano
         extract_substk
         extract_subproj !REPEATED
         autorefine3D_nano
         trajectory_reconstruct3D
         trajectory_swap_stack

         **VALIDATION PROGRAMS
         vizoris !REPATED
         cavgsproc_nano
         cavgseoproc_nano
         ptclsproc_nano

         **MODEL BULDING/ANALYSIS PROGRAMS
         pdb2mrc !REPEATED
         conv_atom_denoise
         detect_atoms
         atoms_stats
         atoms_register
         crys_score
         tseries_atoms_rmsd
         tseries_core_atoms_analysis
         trajectory_core_finder
         trajectory_make_projavgs
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       
