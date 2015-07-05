 原来看zset 的写入其实是更新了三个数据：
1. 记录zset的记录总数。
              ` std::string encode_zsize_key(const Bytes &name){
                  std::string buf;
                  buf.append(1, DataType::ZSIZE);
                  buf.append(name.data(), name.size());
                  return buf;
               }`
2.  按照分数排序的排行榜 key=（name+score+key） 
          `std::string encode_zscore_key(const Bytes & name, const Bytes &key, const Bytes &score){
			std::string buf;
			buf.append(1, DataType::ZSCORE);
			buf.append(1, (uint8_t)name.size());
			buf.append(name.data(), name.size());
		
			int64_t s = score.Int64();
			if(s < 0){
				buf.append(1, '-');
			}else{
				buf.append(1, '=');
			}
			s = encode_score(s);
		
			buf.append((char *)&s, sizeof(int64_t));
			buf.append(1, '=');
			buf.append(key.data(), key.size());
			return buf;
		}` 
3. 按照（name + key）对应score值的（kv存储）
           `std::string encode_zset_key(const Bytes &name, const Bytes &key){
			std::string buf;
			buf.append(1, DataType::ZSET);
			buf.append(1, (uint8_t)name.size());
			buf.append(name.data(), name.size());
			buf.append(1, (uint8_t)key.size());
			buf.append(key.data(), key.size());
			return buf;
		}` 

下面以zset写入命令看，是如何更新这个三块数据库的。
            // returns the number of newly added items
            static int zset_one(SSDBImpl *ssdb, const Bytes &name, const Bytes &key, const Bytes &new_score, char log_type){
            int found = ssdb->zget(name, key, &old_score);
            if(found == 0 || old_score != new_score){
                if(found){
                     // delete zscore key
                     k1 = encode_zscore_key(name, key, old_score);
                     ssdb->binlogs->Delete(k1);
                }
                // add zscore key
                k2 = encode_zscore_key(name, key, new_score);
                ssdb->binlogs->Put(k2, "");
                // update zset
                k0 = encode_zset_key(name, key);
                ssdb->binlogs->Put(k0, new_score);
                ssdb->binlogs->add_log(log_type, BinlogCommand::ZSET, k0);
		return found? 0 : 1;
            }
            return 0;
         }
         int SSDBImpl::zset(const Bytes &name, const Bytes &key, const Bytes &score, char log_type){
              Transaction trans(binlogs);
              int ret = zset_one(this, name, key, score, log_type);
              if(ret >= 0){
                  if(ret > 0){
                       if(incr_zsize(this, name, ret) == -1){
                            return -1;
                       }
                   }
                   leveldb::Status s = binlogs->commit();
                   if(!s.ok()){
                       log_error("zset error: %s", s.ToString().c_str());
                       return -1;
                   }
               }
               return ret;
          }

发现这种查询用户排行多少这种时，效率就非常差了；
            int64_t SSDBImpl::zrrank(const Bytes &name, const Bytes &key){
                ZIterator *it = ziterator(this, name, "", "", "", INT_MAX, Iterator::BACKWARD);
                uint64_t ret = 0;
                while(true){
                   if(it->next() == false){
                        ret = -1;
                        break;
                   }
                   if(key == it->key){
                        break;
                   }
                   ret ++;
                }
                delete it;
                return ret;
            }

总结：
  按照score分数范围遍历是很高效的，
  查询用户score分数是 很快的。
  但是查询用户的rank排行，效率就很差，要从小到大遍历。