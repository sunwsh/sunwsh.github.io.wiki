1. ssdb中的 name，key都是不能超过 SSDB_KEY_LEN_MAX= 255;
2. ssdb中hash结构，key 实际上是好长的拼装；
  （由于leveldb是跳表结构(SkipList)，所以ssdb 这个name+key 占用很多空间）
   std::string dbkey = encode_hash_key(name, key);
   leveldb::Status s = db->Get(leveldb::ReadOptions(), dbkey, val);
   std::string encode_hash_key(const Bytes &name, const Bytes &key)
   {
		std::string buf;
		buf.append(1, DataType::HASH);
		buf.append(1, (uint8_t)name.size());
		buf.append(name.data(), name.size());
		buf.append(1, '=');
		buf.append(key.data(), key.size());
		return buf;
  }
3. ssdb中multi_hget 最好不要用，效率不高 应该用 hscan，下面这段是multi_hget，看得出是在循环调用（ serv->ssdb->hget） 
  int proc_multi_hget(NetworkServer *net, Link *link, const Request &req, Response *resp){
	CHECK_NUM_PARAMS(3);
	SSDBServer *serv = (SSDBServer *)net->data;
	resp->push_back("ok");
	Request::const_iterator it=req.begin() + 1;
	const Bytes name = *it;
	it ++;
	for(; it!=req.end(); it+=1){
		const Bytes &key = *it;
		std::string val;
		int ret = serv->ssdb->hget(name, key, &val);
		if(ret == 1){
			resp->push_back(key.String());
			resp->push_back(val);
		}
	}
	return 0;
     }
   应该使用hscan ，它的实现是这样的：
   HIterator* SSDBImpl::hscan(const Bytes &name, const Bytes &start, const Bytes &end, uint64_t limit){
	std::string key_start, key_end;
	key_start = encode_hash_key(name, start);
	if(!end.empty()){
		key_end = encode_hash_key(name, end);
	}
	return new HIterator(this->iterator(key_start, key_end, limit), name);
   }
   Iterator* SSDBImpl::iterator(const std::string &start, const std::string &end, uint64_t limit){
	leveldb::Iterator *it;
	leveldb::ReadOptions iterate_options;
	iterate_options.fill_cache = false;
	it = db->NewIterator(iterate_options);
	it->Seek(start);
	if(it->Valid() && it->key() == start){
		it->Next();
	}
	return new Iterator(it, end, limit);
    }
    template<typename Key, class Comparator>
    inline void SkipList<Key,Comparator>::Iterator::Next() {
     assert(Valid());
      node_ = node_->Next(0);
    }
