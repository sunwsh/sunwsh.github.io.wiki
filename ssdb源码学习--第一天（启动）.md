1. ssdb命令处理函数在  serv.cpp 中注册的，
   #define DEF_PROC(f) int proc_##f(NetworkServer *net, Link *link, const Request &req, Response *resp)
   #define PROC(c, f)     net->proc_map.set_proc(#c, f, proc_##c)
   DEF_PROC(get);
   void SSDBServer::reg_procs(NetworkServer *net){
	    PROC(get, "r");
	}
2. ssdb线程数是写死在 代码中的  ，
		static const int READER_THREADS = 10;
		static const int WRITER_THREADS = 1;
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): writer 0 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 0 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 9 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 2 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 3 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 4 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 5 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 6 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 7 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 8 init
		2015-05-09 09:31:30.253 [DEBUG] worker.cpp(17): reader 1 init
3. ssdb启动时，使用 -d 参数，是为了fork新的进程，实现自动后台运行；
   	if(app_args.is_daemon){
		daemonize();
	}
4. ssdb 启动时 leveldb 参数设置  ；
SSDB* SSDB::open(const Options &opt, const std::string &dir){
	SSDBImpl *ssdb = new SSDBImpl();
	ssdb->options.create_if_missing = true;
	ssdb->options.max_open_files = opt.max_open_files;
	ssdb->options.filter_policy = leveldb::NewBloomFilterPolicy(10);
	ssdb->options.block_cache = leveldb::NewLRUCache(opt.cache_size * 1048576);
	ssdb->options.block_size = opt.block_size * 1024;
	ssdb->options.write_buffer_size = opt.write_buffer_size * 1024 * 1024;
	ssdb->options.compaction_speed = opt.compaction_speed;
	if(opt.compression == "yes"){
		ssdb->options.compression = leveldb::kSnappyCompression;
	}else{
		ssdb->options.compression = leveldb::kNoCompression;
	}
	return NULL;
}

5. ssdb 的重启 和 停止 的 方法 
   停止：
   ./ssdb-server -s stop ./ssdb_shenqu.conf
   重启：
   ./ssdb-server -s restart -d ./ssdb_shenqu.conf
