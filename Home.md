Liste des modifications pour que le plugin fonctionne avec le HTTPS:

# simplesamlphp-2.0/src/SimpleSAML/Utils/HTTP.php : 158

public function getServerPort(): string

$default_port = $this->getServerHTTPS() ? '443' : '80'; => $default_port = $this->getServerHTTPS() ? '80' : '80';

public function getBaseURL()

$baseURL = str_replace("http","https",$baseURL); => $baseURL = str_replace("https","https",$baseURL);

public function getSelfURL(): string

$protocol = $this->getServerHTTPS() ? 'http' : 'https'; => $protocol = $this->getServerHTTPS() ? 'https' : 'https';

# simplesamlphp-2.0/src/SimpleSAML/Auth/Simple.php : 367

protected function getProcessedURL(?string $url = null): string

$scheme = $scheme ?: ($httpUtils->getServerHTTPS() ? 'http' : 'https'); => $scheme = $scheme ?: ($httpUtils->getServerHTTPS() ? 'https' : 'https');
