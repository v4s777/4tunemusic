"use client"

import { useState } from "react"
import Link from "next/link"
import { Button } from "@/components/ui/button"
import { Card, CardContent, CardDescription, CardFooter, CardHeader, CardTitle } from "@/components/ui/card"
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"
import { Badge } from "@/components/ui/badge"
import {
  ArrowRight,
  Calendar,
  ChevronRight,
  Coins,
  ExternalLink,
  Globe,
  Headphones,
  LineChart,
  Lock,
  Music,
  Play,
  Ticket,
  Users,
  Wallet,
} from "lucide-react"

export default function Home() {
  const [activeTab, setActiveTab] = useState("platform")

  return (
    <div className="flex min-h-screen flex-col bg-black text-white">
      <header className="sticky top-0 z-50 w-full border-b border-white/10 bg-black/95 backdrop-blur supports-[backdrop-filter]:bg-black/60">
        <div className="container flex h-16 items-center justify-between">
          <div className="flex items-center gap-2 font-bold">
            <div className="size-8 rounded-full bg-gradient-to-r from-purple-600 to-pink-500 flex items-center justify-center text-white">
              4
            </div>
            <span className="text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-600">
              4tunemusic
            </span>
          </div>
          <nav className="hidden md:flex gap-6">
            <Link href="#platform" className="text-sm font-medium transition-colors hover:text-purple-400">
              Platform
            </Link>
            <Link href="#token" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Token
            </Link>
            <Link href="#events" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Events
            </Link>
            <Link href="#artists" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Artists
            </Link>
            <Link href="#roadmap" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Roadmap
            </Link>
          </nav>
          <div className="flex items-center gap-4">
            <Button
              variant="outline"
              className="hidden md:flex border-purple-500 text-purple-400 hover:bg-purple-500/10"
            >
              Connect Wallet
            </Button>
            <Button className="bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
              Get Tokens
            </Button>
          </div>
        </div>
      </header>
      <main className="flex-1">
        <section className="w-full py-12 md:py-24 lg:py-32 xl:py-48 bg-gradient-to-b from-black to-purple-900/20">
          <div className="container px-4 md:px-6">
            <div className="grid gap-6 lg:grid-cols-2 lg:gap-12 xl:grid-cols-2">
              <div className="flex flex-col justify-center space-y-4">
                <div className="space-y-2">
                  <Badge className="inline-flex items-center rounded-full border border-purple-500/20 bg-purple-500/10 px-3 py-1 text-sm font-medium text-purple-400">
                    Web 3.0 Music Revolution
                  </Badge>
                  <h1 className="text-3xl font-bold tracking-tighter sm:text-5xl xl:text-6xl/none">
                    The First Crypto{" "}
                    <span className="text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-600">
                      Music Coin
                    </span>{" "}
                    For Real-World Events
                  </h1>
                  <p className="max-w-[600px] text-white/70 md:text-xl">
                    Connecting artists, fans, and venues through blockchain technology. Experience concerts, festivals,
                    and events with a new economic model.
                  </p>
                </div>
                <div className="flex flex-col gap-2 min-[400px]:flex-row">
                  <Button
                    size="lg"
                    className="gap-1 bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600"
                  >
                    Join The Movement
                    <ChevronRight className="h-4 w-4" />
                  </Button>
                  <Button
                    size="lg"
                    variant="outline"
                    className="border-purple-500 text-purple-400 hover:bg-purple-500/10"
                  >
                    Watch Demo
                    <Play className="ml-2 h-4 w-4" />
                  </Button>
                </div>
                <div className="flex items-center gap-4 text-sm text-white/60">
                  <div className="flex items-center gap-1">
                    <Users className="h-4 w-4 text-purple-400" />
                    <span>10K+ Users</span>
                  </div>
                  <div className="flex items-center gap-1">
                    <Music className="h-4 w-4 text-purple-400" />
                    <span>500+ Artists</span>
                  </div>
                  <div className="flex items-center gap-1">
                    <Calendar className="h-4 w-4 text-purple-400" />
                    <span>200+ Events</span>
                  </div>
                </div>
              </div>
              <div className="flex items-center justify-center">
                <div className="relative">
                  <div className="absolute -inset-0.5 rounded-xl bg-gradient-to-r from-purple-500 to-pink-500 opacity-75 blur-xl"></div>
                  <div className="relative overflow-hidden rounded-xl border border-white/10 bg-black">
                    <img
                      alt="Music Platform Interface"
                      className="aspect-video w-full object-cover"
                      height="550"
                      src="/placeholder.svg?height=550&width=750"
                      width="750"
                    />
                    <div className="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent"></div>
                    <div className="absolute bottom-4 left-4 right-4 flex items-center justify-between">
                      <div>
                        <h3 className="text-lg font-bold">Electronic Music Festival</h3>
                        <p className="text-sm text-white/70">Powered by 4tunemusicCoin</p>
                      </div>
                      <Button
                        size="sm"
                        className="bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600"
                      >
                        Buy Tickets
                      </Button>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="platform" className="w-full py-12 md:py-24 lg:py-32">
          <div className="container px-4 md:px-6">
            <div className="flex flex-col items-center justify-center space-y-4 text-center">
              <div className="space-y-2">
                <Badge className="inline-flex items-center rounded-full border border-purple-500/20 bg-purple-500/10 px-3 py-1 text-sm font-medium text-purple-400">
                  The Platform
                </Badge>
                <h2 className="text-3xl font-bold tracking-tighter md:text-4xl">Revolutionizing The Music Industry</h2>
                <p className="max-w-[900px] text-white/70 md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
                  Our Web3.0 music platform connects artists directly with fans, eliminating middlemen and creating new
                  economic opportunities.
                </p>
              </div>
            </div>

            <Tabs defaultValue="platform" className="mt-12" onValueChange={setActiveTab}>
              <div className="flex justify-center">
                <TabsList className="bg-black border border-white/10">
                  <TabsTrigger
                    value="platform"
                    className={
                      activeTab === "platform"
                        ? "data-[state=active]:bg-purple-500/20 data-[state=active]:text-purple-400"
                        : ""
                    }
                  >
                    Platform
                  </TabsTrigger>
                  <TabsTrigger
                    value="token"
                    className={
                      activeTab === "token"
                        ? "data-[state=active]:bg-purple-500/20 data-[state=active]:text-purple-400"
                        : ""
                    }
                  >
                    Token
                  </TabsTrigger>
                  <TabsTrigger
                    value="events"
                    className={
                      activeTab === "events"
                        ? "data-[state=active]:bg-purple-500/20 data-[state=active]:text-purple-400"
                        : ""
                    }
                  >
                    Events
                  </TabsTrigger>
                  <TabsTrigger
                    value="artists"
                    className={
                      activeTab === "artists"
                        ? "data-[state=active]:bg-purple-500/20 data-[state=active]:text-purple-400"
                        : ""
                    }
                  >
                    Artists
                  </TabsTrigger>
                </TabsList>
              </div>

              <TabsContent value="platform" className="mt-8">
                <div className="grid gap-6 lg:grid-cols-3">
                  {platformFeatures.map((feature, index) => (
                    <Card key={index} className="bg-black/50 border border-white/10">
                      <CardHeader>
                        <div className="flex h-12 w-12 items-center justify-center rounded-full bg-purple-500/10 text-purple-400">
                          <feature.icon className="h-6 w-6" />
                        </div>
                        <CardTitle className="mt-4">{feature.title}</CardTitle>
                      </CardHeader>
                      <CardContent>
                        <CardDescription className="text-white/70">{feature.description}</CardDescription>
                      </CardContent>
                    </Card>
                  ))}
                </div>
              </TabsContent>

              <TabsContent value="token" className="mt-8">
                <div className="grid gap-6 lg:grid-cols-2">
                  <Card className="bg-black/50 border border-white/10">
                    <CardHeader>
                      <CardTitle>Token Economics</CardTitle>
                    </CardHeader>
                    <CardContent className="space-y-4">
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Total Supply</span>
                        <span className="font-bold">100,000,000 4TUNE</span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Initial Price</span>
                        <span className="font-bold">$0.10 USD</span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Token Type</span>
                        <span className="font-bold">ERC-20</span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Use Cases</span>
                        <span className="font-bold">Tickets, Merch, Artist Support</span>
                      </div>
                      <div className="flex justify-between items-center pb-2">
                        <span>Staking Rewards</span>
                        <span className="font-bold">5-15% APY</span>
                      </div>
                    </CardContent>
                    <CardFooter>
                      <Button className="w-full bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
                        Buy 4TUNE Tokens
                      </Button>
                    </CardFooter>
                  </Card>

                  <Card className="bg-black/50 border border-white/10">
                    <CardHeader>
                      <CardTitle>Token Distribution</CardTitle>
                    </CardHeader>
                    <CardContent className="h-[300px] flex items-center justify-center">
                      <div className="text-center text-white/70">[Token Distribution Chart]</div>
                    </CardContent>
                    <CardFooter className="flex justify-between">
                      <div className="flex items-center gap-2">
                        <div className="h-3 w-3 rounded-full bg-purple-500"></div>
                        <span className="text-sm">Public Sale (40%)</span>
                      </div>
                      <div className="flex items-center gap-2">
                        <div className="h-3 w-3 rounded-full bg-pink-500"></div>
                        <span className="text-sm">Team (15%)</span>
                      </div>
                      <div className="flex items-center gap-2">
                        <div className="h-3 w-3 rounded-full bg-blue-500"></div>
                        <span className="text-sm">Ecosystem (45%)</span>
                      </div>
                    </CardFooter>
                  </Card>
                </div>
              </TabsContent>

              <TabsContent value="events" className="mt-8">
                <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-3">
                  {events.map((event, index) => (
                    <Card key={index} className="bg-black/50 border border-white/10 overflow-hidden">
                      <div className="relative">
                        <img
                          src={event.image || "/placeholder.svg"}
                          alt={event.title}
                          className="w-full h-48 object-cover"
                        />
                        <div className="absolute top-2 right-2">
                          <Badge className="bg-purple-500 hover:bg-purple-600">{event.category}</Badge>
                        </div>
                      </div>
                      <CardHeader>
                        <CardTitle>{event.title}</CardTitle>
                        <CardDescription className="text-white/70">
                          {event.date} • {event.location}
                        </CardDescription>
                      </CardHeader>
                      <CardContent>
                        <p className="text-white/70 mb-4">{event.description}</p>
                        <div className="flex items-center gap-2">
                          <Coins className="h-4 w-4 text-purple-400" />
                          <span className="text-sm">
                            <span className="font-bold text-purple-400">{event.price} 4TUNE</span> or ${event.fiatPrice}{" "}
                            USD
                          </span>
                        </div>
                      </CardContent>
                      <CardFooter>
                        <Button className="w-full bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
                          <Ticket className="mr-2 h-4 w-4" />
                          Buy with 4TUNE
                        </Button>
                      </CardFooter>
                    </Card>
                  ))}
                </div>
                <div className="mt-8 text-center">
                  <Button variant="outline" className="border-purple-500 text-purple-400 hover:bg-purple-500/10">
                    View All Events
                    <ArrowRight className="ml-2 h-4 w-4" />
                  </Button>
                </div>
              </TabsContent>

              <TabsContent value="artists" className="mt-8">
                <div className="grid gap-6 md:grid-cols-2 lg:grid-cols-4">
                  {artists.map((artist, index) => (
                    <Card key={index} className="bg-black/50 border border-white/10 overflow-hidden">
                      <div className="relative">
                        <img
                          src={artist.image || "/placeholder.svg"}
                          alt={artist.name}
                          className="w-full h-48 object-cover"
                        />
                        <div className="absolute inset-0 bg-gradient-to-t from-black to-transparent"></div>
                        <div className="absolute bottom-2 left-2">
                          <Badge className="bg-purple-500 hover:bg-purple-600">{artist.genre}</Badge>
                        </div>
                      </div>
                      <CardHeader>
                        <CardTitle>{artist.name}</CardTitle>
                        <CardDescription className="text-white/70">{artist.followers} followers</CardDescription>
                      </CardHeader>
                      <CardContent>
                        <div className="flex items-center gap-2 mb-4">
                          <Coins className="h-4 w-4 text-purple-400" />
                          <span className="text-sm">
                            <span className="font-bold text-purple-400">{artist.tokenEarned} 4TUNE</span> earned
                          </span>
                        </div>
                      </CardContent>
                      <CardFooter className="flex gap-2">
                        <Button
                          variant="outline"
                          className="w-1/2 border-purple-500 text-purple-400 hover:bg-purple-500/10"
                        >
                          <Headphones className="mr-2 h-4 w-4" />
                          Listen
                        </Button>
                        <Button className="w-1/2 bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
                          Support
                        </Button>
                      </CardFooter>
                    </Card>
                  ))}
                </div>
                <div className="mt-8 text-center">
                  <Button variant="outline" className="border-purple-500 text-purple-400 hover:bg-purple-500/10">
                    Discover More Artists
                    <ArrowRight className="ml-2 h-4 w-4" />
                  </Button>
                </div>
              </TabsContent>
            </Tabs>
          </div>
        </section>

        <section id="token" className="w-full py-12 md:py-24 lg:py-32 bg-gradient-to-b from-purple-900/20 to-black">
          <div className="container px-4 md:px-6">
            <div className="grid gap-6 lg:grid-cols-2 lg:gap-12">
              <div className="flex flex-col justify-center space-y-4">
                <div className="space-y-2">
                  <Badge className="inline-flex items-center rounded-full border border-purple-500/20 bg-purple-500/10 px-3 py-1 text-sm font-medium text-purple-400">
                    4tunemusicCoin
                  </Badge>
                  <h2 className="text-3xl font-bold tracking-tighter md:text-4xl">
                    The First Crypto Music Coin For Real-World Use
                  </h2>
                  <p className="max-w-[600px] text-white/70 md:text-xl">
                    Our 4TUNE token bridges the gap between digital assets and real-world music experiences, creating a
                    new economy for artists and fans.
                  </p>
                </div>
                <div className="space-y-4">
                  {tokenFeatures.map((feature, index) => (
                    <div key={index} className="flex gap-2">
                      <div className="flex h-8 w-8 items-center justify-center rounded-full bg-purple-500/10 text-purple-400 mt-1">
                        <feature.icon className="h-4 w-4" />
                      </div>
                      <div>
                        <h3 className="font-bold">{feature.title}</h3>
                        <p className="text-white/70">{feature.description}</p>
                      </div>
                    </div>
                  ))}
                </div>
                <div>
                  <Button className="bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
                    <Wallet className="mr-2 h-4 w-4" />
                    Get 4TUNE Tokens
                  </Button>
                </div>
              </div>
              <div className="flex items-center justify-center">
                <div className="relative">
                  <div className="absolute -inset-0.5 rounded-xl bg-gradient-to-r from-purple-500 to-pink-500 opacity-75 blur-xl"></div>
                  <Card className="relative bg-black/80 border border-white/10 overflow-hidden">
                    <CardHeader>
                      <CardTitle className="flex items-center gap-2">
                        <Coins className="h-5 w-5 text-purple-400" />
                        4TUNE Token Stats
                      </CardTitle>
                    </CardHeader>
                    <CardContent className="space-y-4">
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Current Price</span>
                        <span className="font-bold text-green-400">
                          $0.15 USD <span className="text-xs text-green-400">+5%</span>
                        </span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Market Cap</span>
                        <span className="font-bold">$15,000,000</span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Circulating Supply</span>
                        <span className="font-bold">40,000,000 4TUNE</span>
                      </div>
                      <div className="flex justify-between items-center border-b border-white/10 pb-2">
                        <span>Total Transactions</span>
                        <span className="font-bold">1,245,678</span>
                      </div>
                      <div className="flex justify-between items-center pb-2">
                        <span>Holders</span>
                        <span className="font-bold">25,432</span>
                      </div>
                      <div className="h-[150px] w-full flex items-center justify-center">
                        <div className="text-center text-white/70">[Price Chart]</div>
                      </div>
                    </CardContent>
                    <CardFooter className="flex gap-2">
                      <Button
                        variant="outline"
                        className="w-1/2 border-purple-500 text-purple-400 hover:bg-purple-500/10"
                      >
                        <ExternalLink className="mr-2 h-4 w-4" />
                        View on Explorer
                      </Button>
                      <Button className="w-1/2 bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600">
                        Trade 4TUNE
                      </Button>
                    </CardFooter>
                  </Card>
                </div>
              </div>
            </div>
          </div>
        </section>

        <section id="roadmap" className="w-full py-12 md:py-24 lg:py-32">
          <div className="container px-4 md:px-6">
            <div className="flex flex-col items-center justify-center space-y-4 text-center">
              <div className="space-y-2">
                <Badge className="inline-flex items-center rounded-full border border-purple-500/20 bg-purple-500/10 px-3 py-1 text-sm font-medium text-purple-400">
                  Roadmap
                </Badge>
                <h2 className="text-3xl font-bold tracking-tighter md:text-4xl">Our Journey to Revolutionize Music</h2>
                <p className="max-w-[900px] text-white/70 md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
                  We're building the future of music consumption and creation, one milestone at a time.
                </p>
              </div>
            </div>

            <div className="mt-12 relative">
              <div className="absolute left-1/2 -translate-x-1/2 top-0 bottom-0 w-0.5 bg-gradient-to-b from-purple-500 to-pink-500"></div>

              <div className="space-y-12">
                {roadmapItems.map((item, index) => (
                  <div
                    key={index}
                    className={`relative flex ${index % 2 === 0 ? "flex-row" : "flex-row-reverse"} gap-8`}
                  >
                    <div className="flex-1 flex flex-col items-center">
                      <div className={`w-full ${index % 2 === 0 ? "text-right" : "text-left"}`}>
                        <Badge
                          className={`mb-2 ${item.completed ? "bg-green-500" : "bg-purple-500/20 text-purple-400"}`}
                        >
                          {item.completed ? "Completed" : "In Progress"}
                        </Badge>
                        <h3 className="text-xl font-bold">{item.title}</h3>
                        <p className="text-white/70 mt-2">{item.description}</p>
                        <div className="mt-4">
                          <span className="text-purple-400 font-bold">{item.date}</span>
                        </div>
                      </div>
                    </div>

                    <div className="absolute left-1/2 -translate-x-1/2 flex items-center justify-center">
                      <div className="h-8 w-8 rounded-full bg-gradient-to-r from-purple-600 to-pink-500 flex items-center justify-center">
                        <item.icon className="h-4 w-4 text-white" />
                      </div>
                    </div>

                    <div className="flex-1"></div>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </section>

        <section className="w-full py-12 md:py-24 lg:py-32 bg-gradient-to-b from-black to-purple-900/20">
          <div className="container px-4 md:px-6">
            <div className="flex flex-col items-center justify-center space-y-4 text-center">
              <div className="space-y-2">
                <Badge className="inline-flex items-center rounded-full border border-purple-500/20 bg-purple-500/10 px-3 py-1 text-sm font-medium text-purple-400">
                  Join The Revolution
                </Badge>
                <h2 className="text-3xl font-bold tracking-tighter md:text-4xl">Be Part of the Future of Music</h2>
                <p className="max-w-[900px] text-white/70 md:text-xl/relaxed lg:text-base/relaxed xl:text-xl/relaxed">
                  Join thousands of artists, fans, and venues already using 4tunemusicCoin to transform the music
                  industry.
                </p>
              </div>
              <div className="flex flex-col gap-2 min-[400px]:flex-row mt-6">
                <Button
                  size="lg"
                  className="gap-1 bg-gradient-to-r from-purple-600 to-pink-500 hover:from-purple-700 hover:to-pink-600"
                >
                  Get Started
                  <ChevronRight className="h-4 w-4" />
                </Button>
                <Button
                  size="lg"
                  variant="outline"
                  className="border-purple-500 text-purple-400 hover:bg-purple-500/10"
                >
                  Read Whitepaper
                  <ExternalLink className="ml-2 h-4 w-4" />
                </Button>
              </div>
            </div>
          </div>
        </section>
      </main>
      <footer className="w-full border-t border-white/10 py-6 md:py-0">
        <div className="container flex flex-col items-center justify-between gap-4 md:h-24 md:flex-row">
          <div className="flex items-center gap-2 font-bold">
            <div className="size-8 rounded-full bg-gradient-to-r from-purple-600 to-pink-500 flex items-center justify-center text-white">
              4
            </div>
            <span className="text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-600">
              4tunemusic
            </span>
          </div>
          <div className="flex gap-4">
            <Link href="#" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Terms
            </Link>
            <Link href="#" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Privacy
            </Link>
            <Link href="#" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Docs
            </Link>
            <Link href="#" className="text-sm font-medium text-white/70 transition-colors hover:text-purple-400">
              Contact
            </Link>
          </div>
          <p className="text-center text-sm leading-loose text-white/40 md:text-left">
            © 2025 4tunemusic. All rights reserved.
          </p>
        </div>
      </footer>
    </div>
  )
}

const platformFeatures = [
  {
    icon: Music,
    title: "Artist Empowerment",
    description:
      "Artists receive direct payments in 4TUNE tokens, eliminating intermediaries and ensuring they receive fair compensation for their work.",
  },
  {
    icon: Ticket,
    title: "Event Ticketing",
    description:
      "Purchase event tickets with 4TUNE tokens at discounted rates compared to fiat currency, with anti-scalping measures built in.",
  },
  {
    icon: Globe,
    title: "Global Accessibility",
    description:
      "Access music events worldwide with a single currency, eliminating exchange fees and cross-border payment issues.",
  },
]

const tokenFeatures = [
  {
    icon: Ticket,
    title: "Event Tickets & VIP Access",
    description:
      "Use 4TUNE tokens to purchase tickets for concerts, festivals, and exclusive VIP experiences at discounted rates.",
  },
  {
    icon: Music,
    title: "Artist Support & Royalties",
    description:
      "Support your favorite artists directly by sending tokens, which they receive instantly without middlemen taking cuts.",
  },
  {
    icon: LineChart,
    title: "Staking & Governance",
    description: "Stake your tokens to earn rewards and participate in platform governance decisions.",
  },
  {
    icon: Lock,
    title: "Secure & Transparent",
    description:
      "All transactions are recorded on the blockchain, ensuring transparency and security for all participants.",
  },
]

const events = [
  {
    title: "Electronic Music Festival",
    date: "June 15-17, 2025",
    location: "Miami, FL",
    description: "The biggest electronic music festival powered by blockchain technology.",
    category: "Festival",
    price: "500",
    fiatPrice: "75",
    image: "/placeholder.svg?height=200&width=400",
  },
  {
    title: "Indie Rock Concert",
    date: "July 8, 2025",
    location: "Austin, TX",
    description: "Discover emerging indie rock artists in this intimate venue.",
    category: "Concert",
    price: "200",
    fiatPrice: "30",
    image: "/placeholder.svg?height=200&width=400",
  },
  {
    title: "Hip Hop Summit",
    date: "August 22-23, 2025",
    location: "New York, NY",
    description: "Celebrating hip hop culture with performances and workshops.",
    category: "Summit",
    price: "350",
    fiatPrice: "50",
    image: "/placeholder.svg?height=200&width=400",
  },
]

const artists = [
  {
    name: "Electronic Pulse",
    genre: "Electronic",
    followers: "250K",
    tokenEarned: "125,000",
    image: "/placeholder.svg?height=200&width=400",
  },
  {
    name: "Lyrical Flow",
    genre: "Hip Hop",
    followers: "180K",
    tokenEarned: "95,000",
    image: "/placeholder.svg?height=200&width=400",
  },
  {
    name: "Guitar Harmony",
    genre: "Rock",
    followers: "120K",
    tokenEarned: "75,000",
    image: "/placeholder.svg?height=200&width=400",
  },
  {
    name: "Vocal Dreams",
    genre: "Pop",
    followers: "300K",
    tokenEarned: "150,000",
    image: "/placeholder.svg?height=200&width=400",
  },
]

const roadmapItems = [
  {
    title: "Platform Launch",
    description: "Initial launch of the 4tunemusic platform with basic functionality for artists and fans.",
    date: "Q1 2024",
    completed: true,
    icon: Globe,
  },
  {
    title: "Token Launch & Exchange Listings",
    description: "4TUNE token launch on major exchanges with initial liquidity pools.",
    date: "Q2 2024",
    completed: true,
    icon: Coins,
  },
  {
    title: "Event Integration",
    description: "Partnership with major event organizers to accept 4TUNE tokens for ticket purchases.",
    date: "Q3 2024",
    completed: false,
    icon: Calendar,
  },
  {
    title: "Mobile App Release",
    description: "Launch of mobile applications for iOS and Android with wallet functionality.",
    date: "Q4 2024",
    completed: false,
    icon: Wallet,
  },
  {
    title: "Global Expansion",
    description: "Expansion to international markets with localized event partnerships.",
    date: "Q1 2025",
    completed: false,
    icon: Globe,
  },
]

