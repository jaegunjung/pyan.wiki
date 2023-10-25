1. Download from https://github.com/jaegunjung/pyan
2.1 Download msi file in https://graphviz.gitlab.io/_pages/Download/Download_windows.html
2.2 Install
3. D:\jjung_bitbucket\python\test_file_parsers>python C:\Anaconda\Scripts\pyan_a0.py --dot -c -g -n -x 
parse_test_files_test.py generate_paths\generate_test_data_paths.py generate_paths\parse_dirs.py 
generate_paths\filters.py generate_paths\get_headers.py generate_paths\calculate_file_rank.py 
frankenfile\frankenfile_maker.py frankenfile\make_knitting_list.py frankenfile\construct_franken_df.py 
frankenfile\construct_frankenfile_path.py frankenfile\save_the_frankenfile.py frankenfile\make_data_path_row.py 
generate_paths\calculate_file_rank.py analysis\main.py analysis\gen_dcform_sum_cyc_raw.py analysis\load_data.py 
analysis\prepare_data.py frankenfile\tester_from_datafilepath.py analysis\common.py analysis\by_cycle_summary.py 
analysis\cycling_restcycle_analysis.py analysis\t1_buffer_analysis.py analysis\cath_hysteresis_bycyc.py 
analysis\anode_hysteresis_bycyc.py analysis\delta_v_by_cycle.py analysis\dqdv_by_cycle.py 
analysis\dc_form_sum.py analysis\cathode_knee.py analysis\extract_crate.py | fdp -Tpng -oresult_a0.png
