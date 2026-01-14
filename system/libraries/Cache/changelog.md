Fork to manage del by pattern on redis

Cache.php

	// ------------------------------------------------------------------------
	
	/**
	 * Clean the cache by prefix (nick)
	 *
	 * @return	integer total deletion
	 */
	public function removePattern($prefix)
	{
		return $this->{$this->_adapter}->removePattern($prefix);
	}
	
	/**
	 * Load keys cache by findPattern (nick)
	 *
	 * @return	array
	 */
	public function findPattern($prefix)
	{
		return $this->{$this->_adapter}->findPattern($prefix);
	}
	
	/**
	 * Get current adapter (nick)
	 *
	 * @return	array
	 */
	public function getAdapter()
	{
		return $this->_adapter;
	}
	
drivers\Cache_redis.php


	// change nick here to add redis driver on php 7.4
	isset(static::$_delete_name) OR static::$_delete_name = version_compare(phpversion('phpredis'), '5', '>=') OR static::$_delete_name = version_compare(phpversion('redis'), '5', '>=')
		? 'del'
		: 'delete';
		
		
	// change nick here to add redis driver on php 7.4, drivers 5.2.2
	// https://github.com/bcit-ci/CodeIgniter/issues/5840
	isset(static::$_remove_name) OR static::$_remove_name = version_compare(phpversion('phpredis'), '5', '>=') OR static::$_remove_name = version_compare(phpversion('redis'), '5', '>=')
		? 'sRem'
		: 'sRemove';
			
	/**
	 * Save cache
	 *
	 * @param	string	$id	Cache ID
	 * @param	mixed	$data	Data to save
	 * @param	int	$ttl	Time to live in seconds
	 * @param	bool	$raw	Whether to store the raw value (unused)
	 * @return	bool	TRUE on success, FALSE on failure
	 */
	public function save($id, $data, $ttl = 60, $raw = FALSE)
	{
		if (is_array($data) OR is_object($data))
		{
			if ( ! $this->_redis->sIsMember('_ci_redis_serialized', $id) && ! $this->_redis->sAdd('_ci_redis_serialized', $id))
			{
				return FALSE;
			}

			isset($this->_serialized[$id]) OR $this->_serialized[$id] = TRUE;
			$data = serialize($data);
		}
		else
		{
			$this->_redis->{static::$_remove_name}('_ci_redis_serialized', $id); // nick
			//$this->_redis->sRemove('_ci_redis_serialized', $id);
		}

		return $this->_redis->set($id, $data, $ttl);
	}
	
	/**
	 * Delete from cache
	 *
	 * @param	string	$key	Cache key
	 * @return	bool
	 */
	public function delete($key)
	{
		if ($this->_redis->{static::$_delete_name}($key) !== 1)
		{
			return FALSE;
		}

		$this->_redis->{static::$_remove_name}('_ci_redis_serialized', $key); // nick
		//$this->_redis->sRemove('_ci_redis_serialized', $key);

		return TRUE;
	}

	// ------------------------------------------------------------------------
		
	/**
	 * Clean cache by removePattern (nick)
	 *
	 * @return	total deletion
	 */
	public function removePattern($prefix)
	{
		return \Webcreators\Tools\Redis::flushRedisMultipleHashKeyUsingPattern("*".$prefix."*", $this->_redis); 	
	}
	
	/**
	 * Load keys cache by findPattern (nick)
	 *
	 * @return	array
	 */
	public function findPattern($prefix)
	{
		return \Webcreators\Tools\Redis::findRedisMultipleHashKeyUsingPattern("*".$prefix."*", $this->_redis); 	
	}
	
	+ increment with hIncrBy
	+ decrement with hIncrBy
		
		
drivers\Cache_file.php


	/**
	 * Get all data
	 *
	 * Internal method to get all the relevant data about a cache item
	 *
	 * @param	string	$id	Cache ID
	 * @return	mixed	Data array on success or FALSE on failure
	 */
	protected function _get($id)
	{
		if ( ! is_file($this->_cache_path.$id))
		{
			return FALSE;
		}

		$data = unserialize(file_get_contents($this->_cache_path.$id));

		if ($data['ttl'] > 0 && time() > $data['time'] + $data['ttl'])
		{
			if ($data['ttl'] == 60 && is_int($data['data'])) {
				// do nothing as it's permanent incement/decrement value (nick)
			} else {
				file_exists($this->_cache_path.$id) && unlink($this->_cache_path.$id);
				return FALSE;
			}
		}

		return $data;
	}
