
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML+RDFa 1.0//EN" "http://www.w3.org/MarkUp/DTD/xhtml-rdfa-1.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en" version="XHTML+RDFa 1.0" dir="ltr"
  xmlns:og="http://ogp.me/ns#"
  xmlns:article="http://ogp.me/ns/article#"
  xmlns:book="http://ogp.me/ns/book#"
  xmlns:profile="http://ogp.me/ns/profile#"
  xmlns:video="http://ogp.me/ns/video#"
  xmlns:product="http://ogp.me/ns/product#">
<head profile="http://www.w3.org/1999/xhtml/vocab">
	<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0" />
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<link rel="shortcut icon" href="https://severalnines.com/sites/all/themes/severalnines2016/favicon.ico" type="image/vnd.microsoft.icon" />
<meta name="description" content="Kubernetes is a system for managing containerized applications in a clustered environment. It provides basic mechanisms for deployment, maintenance and scaling of applications on public, private or hybrid setups. It also comes with self-healing features where containers can be auto provisioned, restarted or even replicated." />
<meta name="keywords" content="automation, cloud, cluster, deployment, devops, docker, installation, MariaDB, MySQL, operations, scaling" />
<meta name="generator" content="Drupal 7 (http://drupal.org)" />
<link rel="image_src" href="https://severalnines.com/sites/default/files/kube7-logo_0.png" />
<link rel="canonical" href="https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services" />
<link rel="shortlink" href="https://severalnines.com/node/4430" />
<meta property="og:site_name" content="Severalnines" />
<meta property="og:type" content="article" />
<meta property="og:url" content="https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services" />
<meta property="og:title" content="Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services" />
<meta property="og:description" content="Kubernetes is a system for managing containerized applications in a clustered environment. It provides basic mechanisms for deployment, maintenance and scaling of applications on public, private or hybrid setups. It also comes with self-healing features where containers can be auto provisioned, restarted or even replicated." />
<meta property="og:updated_time" content="2017-08-08T02:29:37+02:00" />
<meta property="og:image" content="https://severalnines.com/sites/default/files/kube7-logo_0.png" />
<meta property="article:published_time" content="2015-05-20T09:18:14+02:00" />
<meta property="article:modified_time" content="2017-08-08T02:29:37+02:00" />
	<title>Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services | Severalnines</title>
	<link type="text/css" rel="stylesheet" href="https://severalnines.com/sites/default/files/css/css_xE-rWrJf-fncB6ztZfd2huxqgxu4WO-qwma6Xer30m4.css" media="all" />
<link type="text/css" rel="stylesheet" href="https://severalnines.com/sites/default/files/css/css_BFIzDZNGsdpH7NKFbulvqi4ea7eKiFAstAb_ci0Txyo.css" media="all" />
<link type="text/css" rel="stylesheet" href="https://severalnines.com/sites/default/files/css/css_hgxXYlKs5XNkkzs2AvrREIN6KjinCDbG6gdqT_3C-uM.css" media="all" />
<link type="text/css" rel="stylesheet" href="https://severalnines.com/sites/default/files/css/css_QrwGgQrUMfhahQbn4YIaG_3N3XvUbdQkFSbC5uP18qA.css" media="all" />
	<script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_6YtRbf8_KFEFDvwI6BaUTR7O4cgQyoQS_1oX3F-aSwk.js"></script>
<script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_QIcmXjuPGqmI21y6RSVILzKIb05-4OQKTPz4G6ueBJM.js"></script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('user-login-form|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('user-login|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('user-register|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('user-login-block|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('user-register-form|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('-s9s-password-reset-form|name');
//--><!]]>
</script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
antibot_forms.push('-s9s-subscribe-form|email');
//--><!]]>
</script>
<script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_gPqjYq7fqdMzw8-29XWQIVoDSWTmZCGy9OqaHppNxuQ.js"></script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
(function(i,s,o,g,r,a,m){i["GoogleAnalyticsObject"]=r;i[r]=i[r]||function(){(i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)})(window,document,"script","https://www.google-analytics.com/analytics.js","ga");ga("create", "UA-1514502-5", {"cookieDomain":".severalnines.com"});ga("send", "pageview");
//--><!]]>
</script>
<script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_tzEGTRyjbSNo4GS4Eh6_ZJb5BgaDvQF9UshkdxwThp0.js"></script>
<script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_IoNRagv0smF5PNHOZpwpxiMf3n469AHmttD6A2KEKUg.js"></script>
<script type="text/javascript">
<!--//--><![CDATA[//><!--
jQuery.extend(Drupal.settings, {"basePath":"\/","pathPrefix":"","ajaxPageState":{"theme":"severalnines2016","theme_token":"xUHfvk1QOk5NJ1M8FJ6KmR3TUA_7ILXAd8xMjo21wPM","js":{"sites\/all\/modules\/contrib\/pardot\/pardot.js":1,"sites\/all\/modules\/custom\/s9s_subscription\/cssjs\/scripts.js":1,"sites\/all\/modules\/custom\/s9s_webinars\/cssjs\/scripts.js":1,"sites\/all\/themes\/severalnines2016\/js\/user.js":1,"sites\/all\/themes\/severalnines2016\/js\/preloader.js":1,"sites\/all\/themes\/severalnines2016\/js\/popup.js":1,"sites\/all\/themes\/severalnines2016\/js\/jquery.form.min.js":1,"sites\/all\/themes\/severalnines2016\/js\/retina.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shCore.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushBash.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushJScript.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushPerl.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushSql.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushJava.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushPhp.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shBrushYaml.js":1,"sites\/all\/themes\/severalnines2016\/js\/syntaxhighlighter\/shConvert.js":1,"sites\/all\/themes\/severalnines2016\/js\/cc_block.js":1,"sites\/all\/themes\/severalnines2016\/js\/blog.js":1,"sites\/all\/modules\/custom\/s9s_chat_utm_personalizer\/js\/scripts.js":1,"sites\/all\/modules\/contrib\/jquery_update\/replace\/jquery\/1.9\/jquery.min.js":1,"misc\/jquery.once.js":1,"misc\/drupal.js":1,"sites\/all\/modules\/custom\/antibot\/js\/antibot.js":1,"0":1,"1":1,"2":1,"3":1,"4":1,"5":1,"6":1,"sites\/all\/modules\/contrib\/google_analytics\/googleanalytics.js":1,"7":1,"sites\/all\/modules\/contrib\/disqus\/disqus.js":1,"sites\/all\/themes\/severalnines2016\/js\/jquery-1.9.1.min.js":1,"sites\/all\/themes\/severalnines2016\/js\/scripts.js":1},"css":{"modules\/system\/system.base.css":1,"modules\/system\/system.menus.css":1,"modules\/system\/system.messages.css":1,"modules\/system\/system.theme.css":1,"sites\/all\/modules\/contrib\/date\/date_api\/date.css":1,"sites\/all\/modules\/contrib\/date\/date_popup\/themes\/datepicker.1.7.css":1,"modules\/field\/theme\/field.css":1,"sites\/all\/modules\/contrib\/logintoboggan\/logintoboggan.css":1,"modules\/node\/node.css":1,"modules\/search\/search.css":1,"modules\/user\/user.css":1,"sites\/all\/modules\/contrib\/views\/css\/views.css":1,"sites\/all\/modules\/contrib\/ckeditor\/css\/ckeditor.css":1,"sites\/all\/modules\/contrib\/ctools\/css\/ctools.css":1,"sites\/all\/modules\/contrib\/panels\/css\/panels.css":1,"sites\/all\/themes\/severalnines2016\/css\/preloader.css":1,"sites\/all\/themes\/severalnines2016\/css\/popup.css":1,"sites\/all\/themes\/severalnines2016\/css\/fonts.css":1,"sites\/all\/themes\/severalnines2016\/css\/icons.css":1,"sites\/all\/themes\/severalnines2016\/css\/retina.css":1,"sites\/all\/themes\/severalnines2016\/css\/syntaxhighlighter\/shCoreDefault.css":1,"sites\/all\/themes\/severalnines2016\/css\/blog.css":1,"sites\/all\/themes\/severalnines2016\/css\/cc_block.css":1,"sites\/all\/modules\/contrib\/widgets\/widgets.css":1,"sites\/all\/themes\/severalnines2016\/css\/styles.css":1}},"pardot":{"pardot_a_id":"139181","pardot_c_id":"5768","score":""},"googleanalytics":{"trackOutbound":1,"trackMailto":1,"trackDownload":1,"trackDownloadExtensions":"7z|aac|arc|arj|asf|asx|avi|bin|csv|doc(x|m)?|dot(x|m)?|exe|flv|gif|gz|gzip|hqx|jar|jpe?g|js|mp(2|3|4|e?g)|mov(ie)?|msi|msp|pdf|phps|png|ppt(x|m)?|pot(x|m)?|pps(x|m)?|ppam|sld(x|m)?|thmx|qtm?|ra(m|r)?|sea|sit|tar|tgz|torrent|txt|wav|wma|wmv|wpd|xls(x|m|b)?|xlt(x|m)|xlam|xml|z|zip","trackDomainMode":1},"disqus":{"domain":"severalnines","url":"https:\/\/severalnines.com\/blog\/installing-kubernetes-cluster-minions-centos7-manage-pods-services","title":"Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services","identifier":"node\/4430"}});
//--><!]]>
</script>
</head>
<body class="html not-front not-logged-in no-sidebars page-node page-node- page-node-4430 node-type-blog" >
<!-- Yandex.Metrika counter -->
<script type="text/javascript" >
    (function (d, w, c) {
        (w[c] = w[c] || []).push(function() {
            try {
                w.yaCounter34081280 = new Ya.Metrika({
                    id:34081280,
                    clickmap:true,
                    trackLinks:true,
                    accurateTrackBounce:true,
                    webvisor:true
                });
            } catch(e) { }
        });

        var n = d.getElementsByTagName("script")[0],
            s = d.createElement("script"),
            f = function () { n.parentNode.insertBefore(s, n); };
        s.type = "text/javascript";
        s.async = true;
        s.src = "https://mc.yandex.ru/metrika/watch.js";

        if (w.opera == "[object Opera]") {
            d.addEventListener("DOMContentLoaded", f, false);
        } else { f(); }
    })(document, window, "yandex_metrika_callbacks");
</script>
<noscript><div><img src="https://mc.yandex.ru/watch/34081280" style="position:absolute; left:-9999px;" alt="" /></div></noscript>
<!-- /Yandex.Metrika counter --><div id="page">
	<div id="header">
		<div class="container">
			<div class="logo"><a href="/" rel="home" title="Home"><img src="https://severalnines.com/sites/all/themes/severalnines2016/images/logo.svg" alt="Severalnines - control your database infrastructure" /></a></div>
			<div class="content">
				<div class="usermenu">
					<ul class="menu"><li class="first leaf"><a href="/user/login" class="login_url">Login</a></li>
<li class="last leaf"><a href="/user/register">Sign up</a></li>
</ul>				</div>
				<div class="navigation">
					<div class="menu_icon"></div>
					<div class="menu_bg">
						<ul class="menu"><li class="first expanded product"><a href="/product/clustercontrol" title="ClusterControl for MySQL, MongoDB &amp; PostgreSQL" class="w_dropdown">Product</a><ul class="menu"><li class="first expanded main_row"><a href="/product/clustercontrol" class="cc_logo">ClusterControl</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol/deploy" class="deploy">Deploy</a></li>
<li class="leaf"><a href="/product/clustercontrol/manage" class="manage">Manage</a></li>
<li class="leaf"><a href="/product/clustercontrol/monitor" class="monitor">Monitor</a></li>
<li class="last leaf"><a href="/product/clustercontrol/scale" class="scale">Scale</a></li>
</ul></li>
<li class="last expanded columns"><a href="/product/clustercontrol">Columns</a><ul class="menu"><li class="first expanded column technologies" id="Technologies"><a href="/product/clustercontrol">Technologies</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol/for_mysql">For MySQL</a></li>
<li class="leaf"><a href="/product/clustercontrol/mariadb-database-management-system">For MariaDB</a></li>
<li class="leaf"><a href="/product/clustercontrol/for_mongodb">For MongoDB</a></li>
<li class="leaf"><a href="/product/clustercontrol/for_postgresql">For PostgreSQL</a></li>
<li class="last leaf community_edition"><a href="/product/clustercontrol/clustercontrol-community-edition">ClusterControl Free Community Edition</a></li>
</ul></li>
<li class="expanded column features" id="Features"><a href="/product/clustercontrol">Features</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol/mysql-replication-database-management-system">For MySQL Replication</a></li>
<li class="leaf"><a href="/product/clustercontrol/galera-cluster-database-management-system">For Galera Cluster</a></li>
<li class="leaf"><a href="/product/clustercontrol/mysql-load-balancing-proxysql">For ProxySQL</a></li>
<li class="leaf"><a href="/product/clustercontrol/open-source-database-security">Database Security</a></li>
<li class="leaf"><a href="/product/clustercontrol/command-line-client-cli">Command Line Client</a></li>
<li class="leaf"><a href="/product/clustercontrol/developer_studio">Developer Studio</a></li>
<li class="last leaf"><a href="/product/clustercontrol/integrations">Integrations</a></li>
</ul></li>
<li class="expanded column roles" id="Roles &amp; Users"><a href="/product/clustercontrol">Roles &amp; Users</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol/why-clustercontrol">Why ClusterControl</a></li>
<li class="leaf"><a href="/product/clustercontrol/database-management-roi">IT Leader</a></li>
<li class="leaf"><a href="/product/clustercontrol/database-management-sysadmin-devops">SysAdmin &amp; DevOps</a></li>
<li class="leaf"><a href="/product/clustercontrol/database-management-dbas">Database Administrator (DBA)</a></li>
<li class="last leaf"><a href="/product/clustercontrol/solutions-architect-database-infrastructure">Solutions Architect</a></li>
</ul></li>
<li class="last expanded column industries" id="Industries"><a href="/product/clustercontrol">Industries</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol/financial-technology">For Financial Technology</a></li>
<li class="last leaf"><a href="/product/clustercontrol/streaming-video">For Streaming Video</a></li>
</ul></li>
</ul></li>
<div class="product_menu_bg"></div></ul></li>
<li class="leaf"><a href="/download-clustercontrol-database-management-system">Download</a></li>
<li class="leaf"><a href="/pricing">Plans &amp; Pricing</a></li>
<li class="expanded"><a href="/resources/webinars" class="menu-title-resources w_dropdown">Resources</a><ul class="menu"><li class="first leaf"><a href="/resources/webinars">Webinars</a></li>
<li class="leaf"><a href="/resources/whitepapers">Whitepapers</a></li>
<li class="leaf"><a href="/resources/tutorials">Tutorials</a></li>
<li class="last leaf"><a href="/resources/trainings">Trainings</a></li>
</ul></li>
<li class="expanded"><a href="https://severalnines.com/docs" class="w_dropdown">Support</a><ul class="menu"><li class="first leaf"><a href="https://severalnines.com/docs">Documentation</a></li>
<li class="leaf"><a href="http://support.severalnines.com/forums/20303393-Community-Help" target="_blank">Community Help</a></li>
<li class="leaf"><a href="https://clustercontrol.slack.com/join/shared_invite/MjM5MjU3NTI1NjIzLTE1MDQ4Njk4MzktYzY0OTMwZDQ5OQ" rel="nofollow" target="_blank">ClusterControl on Slack</a></li>
<li class="leaf"><a href="http://support.severalnines.com/categories/20019191-Knowledge-Base" target="_blank">Knowledge Base</a></li>
<li class="last leaf"><a href="http://support.severalnines.com/home" target="_blank">Get Support</a></li>
</ul></li>
<li class="leaf active-trail"><a href="/blog" class="active-trail">Blog</a></li>
<li class="last expanded"><a href="/about-us/company" class="w_dropdown">About us</a><ul class="menu"><li class="first leaf"><a href="/about-us/company">Company</a></li>
<li class="leaf"><a href="/about-us/in-the-news">In the news</a></li>
<li class="leaf"><a href="/about-us/careers">Careers</a></li>
<li class="leaf"><a href="/about-us/events">Events</a></li>
<li class="leaf"><a href="/about-us/meetups">Meetups</a></li>
<li class="leaf"><a href="/about-us/customers">Customers</a></li>
<li class="leaf"><a href="/about-us/partners">Partners</a></li>
<li class="last leaf"><a href="/about-us/contact-us">Contact us</a></li>
</ul></li>
</ul>					</div>
				</div>
							</div>
		</div>
	</div><!-- /#header -->
	<div id="content">
		<div class="page_row blog_header">
			<div class="container">
				<div class="title">Severalnines Blog</div>
				<div class="subtitle">The automation and management blog for open source databases</div>
			</div>
		</div>
		<div id="messages">
			<div class="containter">
							</div>
		</div><!-- /#messages -->
		<div class="tabs-wrapper">
			<div class="tabs container">
							</div>
		</div><!-- /.tabs-wrapper -->
		  <div class="region region-content">
    <div id="block-system-main" class="block block-system">

    
  <div class="content">
    <div class="page_row node_content blog_post">
	<div class="container w800">
		<div id="node-4430" class="node node-blog node-promoted node-full clearfix" itemscope itemtype="http://schema.org/BlogPosting">
			<div class="before_text">
				<div class="back_link">
					<a href="/blog">Back to Blog</a>
				</div>
				<h1 itemprop="headline">Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services</h1>
				<div class="author_date_categories">
					<a href="/blog?author=110" class="author">Severalnines</a>
					<div class="date" itemprop="datePublished" content="2015-05-20T09:18:14+02:00">May 20, 2015</div>
					<div class="categories">
						<div class="title">Posted in:</div>
						<div class="categories_inner">
							<a href="/blog?categories=306" itemprop="articleSection">Devops</a>
						</div>
					</div>
				</div>
				<div class="meta hidden">
					<div itemprop="publisher" itemscope itemtype="http://schema.org/Organization">
						<div itemprop="name">Severalnines</div>
						<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
					</div>
					<img src="https://severalnines.com/sites/default/files/kube7-logo_0.png" itemprop="image" />
					<div class="date" itemprop="dateModified" content="2017-08-08T02:29:37+02:00">August 08, 2017</div>
					<link itemprop="mainEntityOfPage" href="https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services" />
				</div>
			</div>
			<div class="text clear" itemprop="articleBody">
				<div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even"><p><em>Note: This post updated on 28th April 2015 with updated installation steps.</em></p>

<p>Kubernetes is a system for managing containerized applications in a clustered environment. It provides basic mechanisms for deployment, maintenance and scaling of applications on public, private or hybrid setups. It also comes with self-healing features where containers can be auto provisioned, restarted or even replicated.</p>

<div class="image">
<div class="image_inner"><img src="https://severalnines.com/sites/default/files/kube7-logo.png" style="width: 560px; height: 136px;" /></div>
</div>

<p>Kubernetes is still at an early stage, please expect design and API changes over the coming year. In this blog post, we’ll show you how to install a Kubernetes cluster with three minions on CentOS 7, with an example on how to manage pods and services.</p>

<h2>Kubernetes Components</h2>

<div class="related related_right">
<div class="related_inner">
<div class="title">Related resources</div>

<div class="content">
<div class="line"><a href="https://severalnines.com/blog/mysql-docker-running-galera-cluster-production-clustercontrol-kubernetes"><span class="icon blog"> </span><span class="title">MySQL on Docker: Running Galera Cluster in Production with ClusterControl on Kubernetes</span></a></div>

<div class="line"><a href="http://severalnines.com/resources/tutorials/mysql-load-balancing-haproxy-tutorial"><span class="icon tutorial"> </span><span class="title">MySQL Load Balancing with HAProxy - Tutorial</span></a></div>

<div class="line"><a href="http://severalnines.com/webinars/how-set-sql-load-balancing-haproxy"><span class="icon webinar"> </span><span class="title">How to Set Up Load Balancing with HAProxy</span></a></div>
</div>
</div>
</div>

<p>Kubernetes works in server-client setup, where it has a master providing centralized control for a number of minions. We will be deploying a Kubernetes master with three minions, as illustrated in the diagram further below.</p>

<p>Kubernetes has several components:</p>

<ul><li>etcd - A highly available key-value store for shared configuration and service discovery.</li>
	<li>flannel - An etcd backed network fabric for containers.</li>
	<li>kube-apiserver - Provides the API for Kubernetes orchestration.</li>
	<li>kube-controller-manager - Enforces Kubernetes services.</li>
	<li>kube-scheduler - Schedules containers on hosts.</li>
	<li>kubelet - Processes a container manifest so the containers are launched according to how they are described.</li>
	<li>kube-proxy - Provides network proxy services.</li>
</ul><h2>Deployment on CentOS 7</h2>

<p>We will need 4 servers, running on CentOS 7.1 64 bit with minimal install. All components are available directly from the CentOS extras repository which is enabled by default. The following architecture diagram illustrates where the Kubernetes components should reside:</p>

<div class="image">
<div class="image_inner"><img src="https://severalnines.com/sites/default/files/kube7-arch.png" style="width: 620px; height: 363px;" /></div>
</div>

<h3>Prerequisites</h3>

<ol><li>
	<p>Disable iptables on each node to avoid conflicts with Docker iptables rules:</p>

	<pre><code class="language-bash">$ systemctl stop firewalld
$ systemctl disable firewalld</code></pre>
	</li>
	<li>
	<p>Install NTP and make sure it is enabled and running:</p>

	<pre><code class="language-bash">$ yum -y install ntp
$ systemctl start ntpd
$ systemctl enable ntpd</code></pre>
	</li>
</ol><h3>Setting up the Kubernetes Master</h3>

<p>The following steps should be performed on the master.</p>

<ol><li>
	<p>Install etcd and Kubernetes through yum:</p>

	<pre><code class="language-bash">$ yum -y install etcd kubernetes</code></pre>
	</li>
	<li>
	<p>Configure etcd to listen to all IP addresses inside /etc/etcd/etcd.conf. Ensure the following lines are uncommented, and assign the following values:</p>

	<pre><code class="language-bash">ETCD_NAME=default
ETCD_DATA_DIR="/var/lib/etcd/default.etcd"
ETCD_LISTEN_CLIENT_URLS="http://0.0.0.0:2379"
ETCD_ADVERTISE_CLIENT_URLS="http://localhost:2379"</code></pre>
	</li>
	<li>
	<p>Configure Kubernetes API server inside /etc/kubernetes/apiserver. Ensure the following lines are uncommented, and assign the following values:</p>

	<pre><code class="language-bash">KUBE_API_ADDRESS="--address=0.0.0.0"
KUBE_API_PORT="--port=8080"
KUBELET_PORT="--kubelet_port=10250"
KUBE_ETCD_SERVERS="--etcd_servers=http://127.0.0.1:2379"
KUBE_SERVICE_ADDRESSES="--service-cluster-ip-range=10.254.0.0/16"
KUBE_ADMISSION_CONTROL="--admission_control=NamespaceLifecycle,NamespaceExists,LimitRanger,SecurityContextDeny,ResourceQuota"
KUBE_API_ARGS=""</code></pre>
	</li>
	<li>
	<p>Start and enable etcd, kube-apiserver, kube-controller-manager and kube-scheduler:</p>

	<pre><code class="language-bash">$ for SERVICES in etcd kube-apiserver kube-controller-manager kube-scheduler; do 
    systemctl restart $SERVICES
    systemctl enable $SERVICES
    systemctl status $SERVICES 
done</code></pre>
	</li>
	<li>
	<p>Define flannel network configuration in etcd. This configuration will be pulled by flannel service on minions:</p>

	<pre><code class="language-bash">$ etcdctl mk /atomic.io/network/config '{"Network":"172.17.0.0/16"}'</code></pre>
	</li>
	<li>
	<p>At this point, we should notice that nodes' status returns nothing because we haven’t started any of them yet:</p>

	<pre><code class="language-bash">$ kubectl get nodes
NAME             LABELS              STATUS</code></pre>
	</li>
</ol><h3>Setting up Kubernetes Minions (Nodes)</h3>

<p>The following steps should be performed on minion1, minion2 and minion3 unless specified otherwise.</p>

<ol><li>
	<p>Install flannel and Kubernetes using yum:</p>

	<pre><code class="language-bash">$ yum -y install flannel kubernetes</code></pre>
	</li>
	<li>
	<p>Configure etcd server for flannel service. Update the following line inside /etc/sysconfig/flanneld to connect to the respective master:</p>

	<pre><code class="language-bash">FLANNEL_ETCD="http://192.168.50.130:2379"</code></pre>
	</li>
	<li>
	<p>Configure Kubernetes default config at /etc/kubernetes/config, ensure you update the KUBE_MASTER value to connect to the Kubernetes master API server:</p>

	<pre><code class="language-bash">KUBE_MASTER="--master=http://192.168.50.130:8080"</code></pre>
	</li>
	<li>
	<p>Configure kubelet service inside /etc/kubernetes/kubelet as below:<br /><em>minion1</em>:</p>

	<pre><code class="language-bash">KUBELET_ADDRESS="--address=0.0.0.0"
KUBELET_PORT="--port=10250"
# change the hostname to this host’s IP address
KUBELET_HOSTNAME="--hostname_override=192.168.50.131"
KUBELET_API_SERVER="--api_servers=http://192.168.50.130:8080"
KUBELET_ARGS=""</code></pre>

	<p><em>minion2</em>:</p>

	<pre><code class="language-bash">KUBELET_ADDRESS="--address=0.0.0.0"
KUBELET_PORT="--port=10250"
# change the hostname to this host’s IP address
KUBELET_HOSTNAME="--hostname_override=192.168.50.132"
KUBELET_API_SERVER="--api_servers=http://192.168.50.130:8080"
KUBELET_ARGS=""</code></pre>

	<p><em>minion3</em>:</p>

	<pre><code class="language-bash">KUBELET_ADDRESS="--address=0.0.0.0"
KUBELET_PORT="--port=10250"
# change the hostname to this host’s IP address
KUBELET_HOSTNAME="--hostname_override=192.168.50.133"
KUBELET_API_SERVER="--api_servers=http://192.168.50.130:8080"
KUBELET_ARGS=""</code></pre>
	</li>
	<li>
	<p>Start and enable kube-proxy, kubelet, docker and flanneld services:</p>

	<pre><code class="language-bash">$ for SERVICES in kube-proxy kubelet docker flanneld; do 
    systemctl restart $SERVICES
    systemctl enable $SERVICES
    systemctl status $SERVICES 
done</code></pre>
	</li>
	<li>
	<p>On each minion, you should notice that you will have two new interfaces added, docker0 and flannel0. You should get different range of IP addresses on flannel0 interface on each minion, similar to below:<br /><em>minion1</em>:</p>

	<pre><code class="language-bash">$ ip a | grep flannel | grep inet
inet 172.17.45.0/16 scope global flannel0</code></pre>

	<p><em>minion2</em>:</p>

	<pre><code class="language-bash">$ ip a | grep flannel | grep inet
inet 172.17.38.0/16 scope global flannel0</code></pre>

	<p><em>minion3</em>:</p>

	<pre><code class="language-bash">$ ip a | grep flannel | grep inet
inet 172.17.93.0/16 scope global flannel0</code></pre>
	</li>
	<li>
	<p>Now login to Kubernetes master node and verify the minions’ status:</p>

	<pre><code class="language-bash">$ kubectl get nodes
NAME             LABELS                                  STATUS
192.168.50.131   kubernetes.io/hostname=192.168.50.131   Ready
192.168.50.132   kubernetes.io/hostname=192.168.50.132   Ready
192.168.50.133   kubernetes.io/hostname=192.168.50.133   Ready</code></pre>
	</li>
</ol><p>You are now set. The Kubernetes cluster is now configured and running. We can start to play around with pods.</p>

<div class="cc_block wp_block">
<div class="header">
<div class="title">Severalnines</div>
</div>

<div class="content bg_img">
<div class="content_inner">
<div class="image"> </div>

<div class="title">DevOps Guide to Database Management</div>

<div class="text">Learn about what you need to know to automate and manage your open source databases</div>

<div class="btn_wr"><a class="btn white download_whitepaper_popup" data-nid="5073" href="/resources/whitepapers#download_whitepaper/5073">Download for Free</a></div>
</div>
</div>
</div>

<h2>Creating Pods (Containers)</h2>

<p>To create a pod, we need to define a yaml file in the Kubernetes master, and use the kubectl command to create it based on the definition. Create a mysql.yaml file:</p>

<pre><code class="language-bash">$ mkdir pods
$ cd pods
$ vim mysql.yaml</code></pre>

<p>And add the following lines:</p>

<pre><code class="language-bash">apiVersion: v1
kind: Pod
metadata:
  name: mysql
  labels:
    name: mysql
spec:
  containers:
    - resources:
        limits :
          cpu: 1
      image: mysql
      name: mysql
      env:
        - name: MYSQL_ROOT_PASSWORD
          # change this
          value: yourpassword
      ports:
        - containerPort: 3306
          name: mysql</code></pre>

<p>Create the pod:</p>

<pre><code class="language-bash">$ kubectl create -f mysql.yaml</code></pre>

<p>It may take a short period before the new pod reaches the Running state. Verify the pod is created and running:</p>

<pre><code class="language-bash">$ kubectl get pods
POD       IP            CONTAINER(S)   IMAGE(S)   HOST                            LABELS       STATUS    CREATED
mysql     172.17.38.2   mysql          mysql      192.168.50.132/192.168.50.132   name=mysql   Running   3 hours</code></pre>

<p>So, Kubernetes just created a Docker container on 192.168.50.132. We now need to create a Service that lets other pods access the mysql database on a known port and host.</p>

<h2>Creating Service</h2>

<p>At this point, we have a MySQL pod inside 192.168.50.132. Define a mysql-service.yaml as below:</p>

<pre><code class="language-xhtml">apiVersion: v1
kind: Service
metadata:
  labels:
    name: mysql
  name: mysql
spec:
  externalIPs:
    - 192.168.50.132
  ports:
    # the port that this service should serve on
    - port: 3306
  # label keys and values that must match in order to receive traffic for this service
  selector:
    name: mysql</code></pre>

<p>Start the service:</p>

<pre><code class="language-bash">$ kubectl create -f mysql-service.yaml</code></pre>

<p>You should get a 10.254.x.x IP range assigned to the mysql service. This is the Kubernetes internal IP address defined in /etc/kubernetes/apiserver. This IP is not routable outside, so we defined the public IP instead (the interface that connected to external network for that minion):</p>

<pre><code class="language-bash">$ kubectl get services
NAME            LABELS                                    SELECTOR     IP               PORT(S)
kubernetes      component=apiserver,provider=kubernetes   &lt;none&gt;       10.254.0.2       443/TCP
kubernetes-ro   component=apiserver,provider=kubernetes   &lt;none&gt;       10.254.0.1       80/TCP
mysql           name=mysql                                name=mysql   10.254.13.156    3306/TCP
                                                                       192.168.50.132</code></pre>

<p>Let’s connect to our database server from outside (we used MariaDB client on CentOS 7):</p>

<pre><code class="language-bash">$ mysql -uroot -p -h192.168.50.132
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MySQL connection id is 4
Server version: 5.6.24 MySQL Community Server (GPL)

Copyright (c) 2000, 2014, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MySQL [(none)]&gt; show variables like '%version%';
+-------------------------+------------------------------+
| Variable_name           | Value                        |
+-------------------------+------------------------------+
| innodb_version          | 5.6.24                       |
| protocol_version        | 10                           |
| slave_type_conversions  |                              |
| version                 | 5.6.24                       |
| version_comment         | MySQL Community Server (GPL) |
| version_compile_machine | x86_64                       |
| version_compile_os      | Linux                        |
+-------------------------+------------------------------+
7 rows in set (0.01 sec)</code></pre>

<p>That’s it! You should now be able to connect to the MySQL container that resides on minion2.</p>

<p>Check out the <a href="https://github.com/GoogleCloudPlatform/kubernetes/tree/master/examples/guestbook" rel="nofollow" target="_blank">Kubernetes guestbook example</a> on how to build a simple, multi-tier web application with Redis in master-slave setup. In a follow-up blog post, we are going to play around with Galera cluster containers on Kubernetes. Stay tuned!</p>

<h2>References</h2>

<ul><li>Creating a Kubernetes Cluster to Run Docker Formatted Container Images - <a href="https://access.redhat.com/articles/1353773" rel="nofollow" target="_blank">https://access.redhat.com/articles/1353773</a></li>
	<li>Kubernetes Github - <a href="https://github.com/googlecloudplatform/kubernetes" rel="nofollow" target="_blank">https://github.com/googlecloudplatform/kubernetes</a></li>
	<li>Persistent Installation of MySQL and WordPress on Kubernetes - <a href="https://github.com/GoogleCloudPlatform/kubernetes/tree/master/examples/mysql-wordpress-pd" rel="nofollow" target="_blank">https://github.com/GoogleCloudPlatform/kubernetes/tree/master/examples/mysql-wordpress-pd</a></li>
</ul></div></div></div>			</div>
			<div class="under_text">
				<div class="tags_share">
					<div class="share">
						Share:
<div id="widgets-element-blog_share" class="widgets widgets-set widgets-set-horizontal widgets-style-horizontal"><div id="widgets-element-socialmedia_socialmedia-facebook-share-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="//www.facebook.com/sharer.php?u=https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services&t=Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services" title="Visit Severalnines on Facebook" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/facebook.png" alt="Facebook icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-twitter-share-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="//twitter.com/share?url=https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services&text=Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services via @Severalnines" title="Tweet this" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/twitter.png" alt="Twitter icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-linkedin-share-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="//www.linkedin.com/shareArticle?mini=true&url=https://severalnines.com/blog/installing-kubernetes-cluster-minions-centos7-manage-pods-services&title=Installing Kubernetes Cluster with 3 minions on CentOS 7 to manage pods and services" title="Share on LinkedIn" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/linkedin.png" alt="LinkedIn icon" ></a></div><div class="widgets-clear"></div></div>					</div>
					<div class="tags">
						<div class="title">Tags:</div>
						<div class="tags_inner">
							<a href="/blog?keywords=%23automation">automation</a>
							<a href="/blog?keywords=%23cloud">cloud</a>
							<a href="/blog?keywords=%23cluster">cluster</a>
							<a href="/blog?keywords=%23deployment">deployment</a>
							<a href="/blog?keywords=%23devops">devops</a>
							<a href="/blog?keywords=%23docker">docker</a>
							<a href="/blog?keywords=%23installation">installation</a>
							<a href="/blog?keywords=%23MariaDB">MariaDB</a>
							<a href="/blog?keywords=%23MySQL">MySQL</a>
							<a href="/blog?keywords=%23operations">operations</a>
							<a href="/blog?keywords=%23scaling">scaling</a>
						</div>
					</div>
				</div>
				<div class="comments">
					<div id="disqus_thread"><noscript><p><a href="http://severalnines.disqus.com/?url=https%3A%2F%2Fseveralnines.com%2Fblog%2Finstalling-kubernetes-cluster-minions-centos7-manage-pods-services">View the discussion thread.</a></p></noscript></div>				</div>
				<div class="meta hidden">
					<div itemprop="author" itemscope itemtype="http://schema.org/Organization">
						<div itemprop="name">Severalnines</div>
						<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
					</div>
				</div>
			</div>
		</div>
	</div>
</div>
<div class="page_row blog_related_posts">
	<h2>Related posts</h2>
	<div class="view view-related-post view-id-related_post view-display-id-related_post_not_series container w800 view-dom-id-f67682fce41b2acb8640de424bbf65b2">
        
  
  
      <div class="view-content">
        <div class="views-row views-row-1 views-row-odd views-row-first col-sm-3">
    <div id="node-5183" class="node node-blog node-promoted node-teaser clearfix" itemscope itemtype="http://schema.org/BlogPosting">
	<a href="/blog/how-secure-galera-cluster-8-tips" class="image" itemprop="url">
		<div class="image_wr">
			<img itemprop="image" src="https://severalnines.com/sites/default/files/styles/155x155/public/galera_padlock_0.png?itok=RJNI1Gsz" alt="" />		</div>
	</a>
	<h2><a href="/blog/how-secure-galera-cluster-8-tips" itemprop="headline">How to Secure Galera Cluster - 8 Tips</a></h2>
	<div class="author_date">
		<a href="/blog?author=322" class="author" itemprop="author">Ashraf Sharif</a>
		<div class="date" itemprop="datePublished" content="2018-01-25T12:57:17+01:00">January 25, 2018</div>
	</div>
	<div class="meta hidden">
		<div itemprop="publisher" itemscope itemtype="http://schema.org/Organization">
			<div itemprop="name">Severalnines</div>
			<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
		</div>
		<div class="date" itemprop="dateModified" content="2018-01-25T15:14:02+01:00">January 25, 2018</div>
		<link itemprop="mainEntityOfPage" href="https://severalnines.com/blog/how-secure-galera-cluster-8-tips" />
	</div>
	<div class="preview" itemprop="description"><div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even"><p>As a distributed database system, Galera Cluster requires additional security measures as compared to a centralized database. Data is distributed across multiple servers or datacenters, with significant data communication across nodes. This blog post covers some important tips to secure your Galera Cluster installation.</p>
</div></div></div></div>
	<div class="categories">
		<div class="title">Posted in:</div>
		<div class="categories_inner">
			<a href="/blog?categories=305" itemprop="articleSection">DB Ops</a>
			<a href="/blog?categories=306" itemprop="articleSection">Devops</a>
			<a href="/blog?categories=308" itemprop="articleSection">Galera</a>
		</div>
	</div>
</div>
  </div>
  <div class="views-row views-row-2 views-row-even col-sm-3">
    <div id="node-5175" class="node node-blog node-promoted node-teaser clearfix" itemscope itemtype="http://schema.org/BlogPosting">
	<a href="/blog/how-secure-your-open-source-databases-clustercontrol" class="image" itemprop="url">
		<div class="image_wr">
			<img itemprop="image" src="https://severalnines.com/sites/default/files/styles/155x155/public/mysql_mongodb_galera_postgresql_secure.png?itok=_2oFuKJN" alt="" />		</div>
	</a>
	<h2><a href="/blog/how-secure-your-open-source-databases-clustercontrol" itemprop="headline">How to Secure Your Open Source Databases with ClusterControl</a></h2>
	<div class="author_date">
		<a href="/blog?author=322" class="author" itemprop="author">Ashraf Sharif</a>
		<div class="date" itemprop="datePublished" content="2018-01-10T10:56:13+01:00">January 10, 2018</div>
	</div>
	<div class="meta hidden">
		<div itemprop="publisher" itemscope itemtype="http://schema.org/Organization">
			<div itemprop="name">Severalnines</div>
			<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
		</div>
		<div class="date" itemprop="dateModified" content="2018-01-10T16:24:48+01:00">January 10, 2018</div>
		<link itemprop="mainEntityOfPage" href="https://severalnines.com/blog/how-secure-your-open-source-databases-clustercontrol" />
	</div>
	<div class="preview" itemprop="description"><div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even"><p>This blog post dives into ClusterControl's features which are built to assist administrators to have a secured database setup in production environment.</p>
</div></div></div></div>
	<div class="categories">
		<div class="title">Posted in:</div>
		<div class="categories_inner">
			<a href="/blog?categories=335" itemprop="articleSection">ClusterControl</a>
			<a href="/blog?categories=305" itemprop="articleSection">DB Ops</a>
			<a href="/blog?categories=306" itemprop="articleSection">Devops</a>
		</div>
	</div>
</div>
  </div>
  <div class="views-row views-row-3 views-row-odd col-sm-3">
    <div id="node-5167" class="node node-blog node-promoted node-teaser clearfix" itemscope itemtype="http://schema.org/BlogPosting">
	<a href="/blog/zero-downtime-network-migration-mysql-galera-cluster-using-relay-node" class="image" itemprop="url">
		<div class="image_wr">
			<img itemprop="image" src="https://severalnines.com/sites/default/files/styles/155x155/public/mysql_migration.png?itok=_h21tDG-" alt="" />		</div>
	</a>
	<h2><a href="/blog/zero-downtime-network-migration-mysql-galera-cluster-using-relay-node" itemprop="headline">Zero Downtime Network Migration with MySQL Galera Cluster using Relay Node</a></h2>
	<div class="author_date">
		<a href="/blog?author=322" class="author" itemprop="author">Ashraf Sharif</a>
		<div class="date" itemprop="datePublished" content="2017-12-20T10:28:02+01:00">December 20, 2017</div>
	</div>
	<div class="meta hidden">
		<div itemprop="publisher" itemscope itemtype="http://schema.org/Organization">
			<div itemprop="name">Severalnines</div>
			<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
		</div>
		<div class="date" itemprop="dateModified" content="2017-12-20T11:08:21+01:00">December 20, 2017</div>
		<link itemprop="mainEntityOfPage" href="https://severalnines.com/blog/zero-downtime-network-migration-mysql-galera-cluster-using-relay-node" />
	</div>
	<div class="preview" itemprop="description"><div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even"><p>This is a step-by-step guide on how to migrate your database service from one network/cloud platform to another, without downtime.</p>
</div></div></div></div>
	<div class="categories">
		<div class="title">Posted in:</div>
		<div class="categories_inner">
			<a href="/blog?categories=305" itemprop="articleSection">DB Ops</a>
			<a href="/blog?categories=306" itemprop="articleSection">Devops</a>
			<a href="/blog?categories=308" itemprop="articleSection">Galera</a>
		</div>
	</div>
</div>
  </div>
  <div class="views-row views-row-4 views-row-even views-row-last col-sm-3">
    <div id="node-5148" class="node node-blog node-promoted node-teaser clearfix" itemscope itemtype="http://schema.org/BlogPosting">
	<a href="/blog/several-ways-intentionally-fail-or-crash-your-mysql-instances-testing" class="image" itemprop="url">
		<div class="image_wr">
			<img itemprop="image" src="https://severalnines.com/sites/default/files/styles/155x155/public/mysql_crash.png?itok=Al0zqh9O" alt="" />		</div>
	</a>
	<h2><a href="/blog/several-ways-intentionally-fail-or-crash-your-mysql-instances-testing" itemprop="headline">Several Ways to Intentionally Fail or Crash your MySQL Instances for Testing</a></h2>
	<div class="author_date">
		<a href="/blog?author=322" class="author" itemprop="author">Ashraf Sharif</a>
		<div class="date" itemprop="datePublished" content="2017-11-17T16:12:32+01:00">November 17, 2017</div>
	</div>
	<div class="meta hidden">
		<div itemprop="publisher" itemscope itemtype="http://schema.org/Organization">
			<div itemprop="name">Severalnines</div>
			<img src="http://severalnines.com/sites/all/themes/severalnines2016/images/severalnines_logo.png" itemprop="logo" />
		</div>
		<div class="date" itemprop="dateModified" content="2017-11-20T09:18:10+01:00">November 20, 2017</div>
		<link itemprop="mainEntityOfPage" href="https://severalnines.com/blog/several-ways-intentionally-fail-or-crash-your-mysql-instances-testing" />
	</div>
	<div class="preview" itemprop="description"><div class="field field-name-body field-type-text-with-summary field-label-hidden"><div class="field-items"><div class="field-item even"><p>This blog post features some ideas (with examples) on how to crash a MySQL server in a Linux environment.</p>
</div></div></div></div>
	<div class="categories">
		<div class="title">Posted in:</div>
		<div class="categories_inner">
			<a href="/blog?categories=305" itemprop="articleSection">DB Ops</a>
			<a href="/blog?categories=306" itemprop="articleSection">Devops</a>
			<a href="/blog?categories=332" itemprop="articleSection">Tips & Tricks</a>
		</div>
	</div>
</div>
  </div>
    </div>
  
  
  
  
  
  
</div></div>
  </div>
</div>
  </div>
	</div>
	<div id="footer">
		<div class="container">
			  <div class="region region-footer">
    <div id="block-menu-menu-footer-menu" class="block block-menu">

    
  <div class="content">
    <ul class="menu"><li class="first expanded"><a href="/product/clustercontrol">Product</a><ul class="menu"><li class="first leaf"><a href="/product/clustercontrol">ClusterControl</a></li>
<li class="last leaf community_edition"><a href="/product/clustercontrol/clustercontrol-community-edition">ClusterControl Free Community Edition</a></li>
</ul></li>
<li class="expanded"><a href="/resources/webinars">Resources</a><ul class="menu"><li class="first leaf"><a href="/resources/webinars">Webinars</a></li>
<li class="leaf"><a href="/resources/whitepapers">Whitepapers</a></li>
<li class="leaf"><a href="/resources/tutorials">Tutorials</a></li>
<li class="last leaf"><a href="/resources/trainings">Trainings</a></li>
</ul></li>
<li class="expanded"><a href="https://severalnines.com/docs" class="footer-menu-colum">Support</a><ul class="menu"><li class="first leaf"><a href="https://severalnines.com/docs">Documentation</a></li>
<li class="leaf"><a href="http://support.severalnines.com/forums/20303393-Community-Help">Community Help</a></li>
<li class="leaf"><a href="https://clustercontrol.slack.com/join/shared_invite/MjM5MjU3NTI1NjIzLTE1MDQ4Njk4MzktYzY0OTMwZDQ5OQ" rel="nofollow" target="_blank">ClusterControl on Slack</a></li>
<li class="leaf"><a href="http://support.severalnines.com/categories/20019191-Knowledge-Base">Knowledge Base</a></li>
<li class="last leaf"><a href="http://support.severalnines.com/home">Get Support</a></li>
</ul></li>
<li class="expanded"><a href="/blog">Blog</a><ul class="menu"><li class="first leaf"><a href="/blog?categories=304">Company News</a></li>
<li class="leaf"><a href="/blog?categories=305">DB Ops</a></li>
<li class="leaf"><a href="/blog?categories=306">Devops</a></li>
<li class="leaf"><a href="/blog?categories=308">Galera</a></li>
<li class="leaf"><a href="/blog?categories=309">MongoDB</a></li>
<li class="leaf"><a href="/blog?categories=311">Product Updates</a></li>
<li class="last leaf"><a href="/blog?categories=332">Tips &amp; Tricks</a></li>
</ul></li>
<li class="last expanded"><a href="/about-us/company">About us</a><ul class="menu"><li class="first leaf"><a href="/about-us/in-the-news">In the news</a></li>
<li class="leaf"><a href="/about-us/careers">Careers</a></li>
<li class="leaf"><a href="/about-us/events">Events</a></li>
<li class="leaf"><a href="/about-us/meetups">Meetups</a></li>
<li class="leaf"><a href="/about-us/customers">Customers</a></li>
<li class="leaf"><a href="/about-us/partners">Partners</a></li>
<li class="last leaf"><a href="/about-us/contact-us">Contact us</a></li>
</ul></li>
</ul>  </div>
</div>
<div id="block-widgets-s-socialmedia-profile-default" class="block block-widgets">

    <h2>Follow Us</h2>
  
  <div class="content">
    <div id="widgets-element-socialmedia_profile-default" class="widgets widgets-set widgets-set-horizontal widgets-style-horizontal"><div id="widgets-element-socialmedia_socialmedia-twitter-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="//twitter.com/Severalnines" title="Visit Severalnines on Twitter" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/twitter.png" alt="Twitter icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-facebook-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="http://www.facebook.com/pages/Severalnines/104774439598301" title="Visit Severalnines on Facebook" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/facebook.png" alt="Facebook icon"></a></div><div id="widgets-element-socialmedia_socialmedia-googleplus-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="http://plus.google.com/116769541282706472091/posts" title="Visit Severalnines on Google+" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/googleplus.png" alt="Google+ icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-linkedin-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="http://www.linkedin.com/company/severalnines" title="Visit Severalnines on LinkedIn" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/linkedin.png" alt="LinkedIn icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-slideshare-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="http://www.slideshare.net/severalnines" title="Visit Severalnines on SlideShare" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/slideshare.png" alt="SlideShare icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-youtube-profile-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="http://www.youtube.com/c/Severalnines" title="Visit Severalnines on YouTube" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/youtube.png" alt="YouTube icon" ></a></div><div id="widgets-element-socialmedia_socialmedia-rss-feed-button" class="widgets widgets-element widgets-element-horizontal widgets-style-horizontal"><a href="/rss.xml" title="Subscribe to  via RSS" target="_blank"><img src="/sites/all/modules/contrib/socialmedia/icons/arbent/clean/32x32/rss.png" alt="RSS icon" ></a></div><div class="widgets-clear"></div></div>  </div>
</div>
<div id="block-s9s-subscription-subscription-form" class="block block-s9s-subscription">

    <h2>Signup for our newsletter</h2>
  
  <div class="content">
    <div id="subscription"><form action="/" method="post" id="-s9s-subscribe-form" accept-charset="UTF-8"><div><div class="form-item form-type-textfield form-item-email">
  <label for="edit-email">Your e-mail <span class="form-required" title="This field is required.">*</span></label>
 <input placeholder="Your e-mail" type="text" id="edit-email" name="email" value="" size="60" maxlength="128" class="form-text required" />
</div>
<input class="btn btn_small form-submit" type="submit" id="edit-submit" name="op" value="Subscribe" /><input type="hidden" name="form_build_id" value="form-OxKLTFRl2smjSFHWkG_yPJgYlwTnDRNp5exNlappx2k" />
<input type="hidden" name="form_id" value="_s9s_subscribe_form" />
</div></form></div>  </div>
</div>
<div id="block-block-2" class="block block-block">

    
  <div class="content">
    <div class="row">
<div class="col-sm-12">
<div class="footer-bottom-section">
<p><span>© Copyright 2014-2018 Severalnines AB. All rights reserved.</span> Severalnines and the Severalnines logo(s) are trademarks of Severalnines AB.</p>

<p>MySQL is a registered trademark of Oracle and/or its affiliates. <span>Other names may be trademarks of their respective owners. © 2014-2018 Severalnines AB.</span></p>
</div>
</div>
</div>
  </div>
</div>
<div id="block-menu-menu-footer-bottom-menu" class="block block-menu">

    
  <div class="content">
    <ul class="menu"><li class="first leaf"><a href="/content/website-policies">Website Policies</a></li>
<li class="last leaf"><a href="/sitemap.xml" class="last">Site Map</a></li>
</ul>  </div>
</div>
  </div>
		</div>
	</div><!-- /#footer -->
</div><!-- /#page --><script type="text/javascript" src="https://severalnines.com/sites/default/files/js/js_cvffbLZa7sWu-NnU2h_eu_2R03RQQ4RQkeQnWfpvKUg.js"></script>
<script type="text/javascript">
window.$zopim||(function(d,s){var z=$zopim=function(c){z._.push(c)},$=z.s=
d.createElement(s),e=d.getElementsByTagName(s)[0];z.set=function(o){z.set.
_.push(o)};z._=[];z.set._=[];$.async=!0;$.setAttribute("charset","utf-8");
$.src="//v2.zopim.com/?3P2DzaW6KX6JrCYBbnEAaeOa2IVmBM5T";z.t=+new Date;$.
type="text/javascript";e.parentNode.insertBefore($,e)})(document,"script");
</script><!-- Start Alexa Certify Javascript -->
<script type="text/javascript">
_atrk_opts = { atrk_acct:"sjBmo1IW1810/9", domain:"severalnines.com",dynamic: true};
(function() { var as = document.createElement('script'); as.type = 'text/javascript'; as.async = true; as.src = "https://d31qbv1cthcecs.cloudfront.net/atrk.js"; var s = document.getElementsByTagName('script')[0];s.parentNode.insertBefore(as, s); })();
</script>
<noscript><img src="https://d5nxst8fruw4z.cloudfront.net/atrk.gif?account=sjBmo1IW1810/9" style="display:none" height="1" width="1" alt="" /></noscript>
<!-- End Alexa Certify Javascript --><!-- Twitter universal website tag code -->
<script>
!function(e,t,n,s,u,a){e.twq||(s=e.twq=function(){s.exe?s.exe.apply(s,arguments):s.queue.push(arguments);
},s.version='1.1',s.queue=[],u=t.createElement(n),u.async=!0,u.src='//static.ads-twitter.com/uwt.js',
a=t.getElementsByTagName(n)[0],a.parentNode.insertBefore(u,a))}(window,document,'script');
// Insert Twitter Pixel ID and Standard Event data below
twq('init','nycjk');
twq('track','PageView');
</script>
<!-- End Twitter universal website tag code --><script type="text/javascript">
//<![CDATA[
(function() {
var _analytics_scr = document.createElement('script');
_analytics_scr.type = 'text/javascript'; _analytics_scr.async = true; _analytics_scr.src = '/_Incapsula_Resource?SWJIYLWA=719d34d31c8e3a6e6fffd425f7e032f3&ns=1&cb=1122801600';
var _analytics_elem = document.getElementsByTagName('script')[0]; _analytics_elem.parentNode.insertBefore(_analytics_scr, _analytics_elem);
})();
// ]]>
</script></body>
</html>